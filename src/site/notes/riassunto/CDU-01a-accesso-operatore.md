---
{"dg-publish":true,"permalink":"/riassunto/cdu-01a-accesso-operatore/","dg-note-properties":{}}
---

# CDU-01a — Accesso dell'operatore e profilazione

**Perimetro:** FE ✅ · BE ✅ — Riferimenti: SRS v10 §2.3, §6.1; ADR-010, ADR-021; ricognizione AS-IS 22/09/2026.

> ✅ **Stato del codice (dev BE, 24/11/2026):** sviluppato. Dal 18/11 il backend verifica il token del PUA con l'IP della postazione, confronta il codice fiscale, legge i due profili e apre la sessione. Dal 24/11 il login restituisce anche nome e cognome dell'operatore: copre il «chi sono». Da CSI mancano i codici dei profili, le credenziali e gli utenti di prova.

## Cosa fa

È la porta d'ingresso della Webapp Operatore. L'operatore arriva dal PUA già autenticato, il sistema verifica che sia un operatore abilitato, legge il suo profilo e gli apre la webapp (ricerca assistito e Back Office).

Il CDU-01 originale comprendeva anche l'accesso del cittadino (CDU-01b) e la scelta del delegante. Qui resta **solo la parte operatore**. La verifica delle deleghe (passo 5, variante 6.1.3) **non è a carico del backend**.

## Attore e precondizioni

- Operatore di Back Office, con due profili (call CSI 28/10/2026): operatore di sportello (CDU-06÷11) e profilo di configurazione (CDU-12÷14, nuovo, nome definito da CSI).
- Applicazione "Gestione Consensi BackOffice" registrata sul **Configuratore Regionale** con i due profili. Oggi è censito solo `CONSPREF_WA`; il profilo di configurazione lo crea CSI. È un prerequisito di go-live.

## Flusso

1. L'operatore apre la webapp dal PUA (RUPAR/IRIDE o SPID/CIE/CNS). Il link è diverso da quello della Webapp Cittadino.
2. Il PUA reindirizza alla webapp con un token; la webapp chiama il BFF.
3. Il backend passa a LCCE (Configuratore) **`getTokenInformation2`** il token, l'applicazione CONSPREF e `ipBrowser`, cioè l'IP del browser dell'operatore che il BFF gli passa (se diverso da quello del login: `AUTH_ER_602`). Il token è monouso. **SUCCESSO = operatore abilitato** sul PUA. Il profilo arriva in `funzionalitaAbilitate` (`codiceFunzionalitaPadre`) e serve a distinguere operatore e operatore di configurazione (ST-16, ID-02): il backend legge il profilo, il BFF della Webapp Operatore riserva CDU-12÷14 al profilo di configurazione (dev, 18/12/2026); il legacy leggeva solo l'esito.
4. L'identità dell'operatore (CF, nome, cognome) viene dall'header Shibboleth **`Shib-Iride-IdentitaDigitale`**, formato IRIDE a sette campi separati da `/` (`CF/NOME/COGNOME/ID_PROVIDER/TIMESTAMP/LIVELLO/MAC`). Il MAC non è verificato (neanche dal legacy): la garanzia è la rete (vedi sotto). Il CF non viene da LCCE. ~~Il controllo AS-IS su AURA e profilo operatore non filtra.~~ Corretto al passo 5.
5. Il CF deve essere presente su AURA, altrimenti l'accesso è negato. Al primo accesso l'operatore viene registrato in `cons_t_operatorebo`; `cons_d_operatore` contiene solo i tipi di operatore (OPERATORE_BKO, SERVIZI_ASR, WA_CITT). ~~La verifica del profilo risponde sempre SUCCESSO e non blocca. Una volta entrato, l'operatore vede tutte le funzioni (verifica del dev BE sul codice, 12/11/2026).~~ Dal 24/11/2026 l'accesso è negato se i requisiti di accesso non corrispondono ai profili dedicati a CONSPREF provenienti dal Configuratore (operatore e operatore di configurazione). I codici dei profili li deve ancora dare CSI (ID-02, ST-16).
6. Il frontend mostra solo le sezioni abilitate. Con due profili, ciascuno vede solo le proprie, senza visibilità incrociata; chi lavora in tutte e due le aree riceve entrambi i profili (decisione Exprivia dell'11/12/2026).
7. Logout / pulizia sessione.

Errori: se il PUA o il servizio token non rispondono, pagina d'errore generica senza dettagli tecnici.

## Riferimento AS-IS (da riprodurre come comportamento)

| Endpoint AS-IS | Ruolo |
|---|---|
| `GET /cittadino/login` | Legge il CF dalla sessione IRIDE (nessuna credenziale nel body), risponde `{responseServizio: 200/403, codiceFiscaleOperatore}` |
| `GET /cittadino/token/{token}` | `getTokenInformation2` (solo esito SUCCESSO/FALLIMENTO), abilitazione dopo il PUA. Il FE lo chiama una sola volta all'ingresso |
| `GET /cittadino/removeFromSession` | Pulizia sessione |

Attenzione al naming: il prefisso `/cittadino` **non** indica servizi per il cittadino. Sono servizi dell'operatore che lavora *su* un cittadino. Nel TO-BE conviene rinominarli (es. `/operatore/...`): CSI ha accettato che il FE Operatore si adegui ai servizi del nuovo BE (DEV-01).

## Come svilupparlo

**Backend**
- Endpoint di risoluzione token: chiama `getTokenInformation2` (client configurabile: indirizzo e credenziali per ambiente), valida l'esito. LCCE è chiamato dal backend, come AURA. Nessuna registrazione in `csi_log_audit` della verifica del token (non prevista da SRS né AS-IS): basta la traccia in `cons_t_traccia_serv_est` (dev BE, 02/11/2026).
- Lettura dell'identità dall'header `Shib-Iride-IdentitaDigitale`: classe `Identita` riprodotta (equivalente a quella del jar CSI `iridev2-pep-intf-2.0.0`, repo `repart.csi.it`); header non in formato IRIDE → 401. Nei profili `local` e `test` è accettato un CF semplice.
- Spring Security: il filtro di sessione protegge tutte le API della webapp. Il CF operatore va messo nel `SecurityContext` e da lì letto da tutti i CDU (mai dal path).
- Endpoint "chi sono" (CF, nome, abilitazioni) per il FE: coperto dal login, che dal 24/11 restituisce anche nome e cognome.
- Sessione (SRS rev. 1.28): scade dopo 30 minuti di inattività, poi le API rispondono 403. CSRF: cookie di sessione `SameSite=Strict` (con `HttpOnly` e `Secure`), senza modifiche al FE perché la sessione nasce dopo il caricamento della pagina. Il token anti-CSRF si aggiunge solo se il collaudo lo richiede (per OWASP SameSite è una difesa aggiuntiva).
- Tracciare la chiamata al servizio token in `cons_t_traccia_serv_est`.

**Frontend**
- Pagina di ingresso che intercetta il token PUA, chiama il BE e conserva lo stato utente.
- Guard di routing sulle sezioni (Ricerca assistito; Configurazione: Tipi consenso, Informative, Enti/Endpoint).
- Pagina d'errore generica e logout.
- Gestione centralizzata di 401 e 403 (sessione scaduta): messaggio e ritorno al PUA, da concordare tra BE e FE (02/11/2026).

## Dipendenze

Configuratore Regionale e PUA (CSI); specifiche di `getTokenInformation2`. È prerequisito di tutti gli altri CDU della webapp.

## Punti aperti

- **Deployment e sicurezza (SRS rev. 1.22, da concordare con CSI, INT-09):** BFF raggiungibile solo dallo Shibboleth SP; lo SP toglie `Shib-Iride-IdentitaDigitale` se arriva dal client; backend raggiungibile solo dal BFF, da APISAN e, per `ConsprefService`, dai sistemi delle aziende (ADR-027; in V1.0 nessun REST per i SIA, proposta A+D); profilo Spring esplicito in collaudo e produzione (es. `SPRING_PROFILES_ACTIVE=prod`). Il backend ha `spring.profiles.active=local` di default: da togliere (con `local`: `ddl-auto=update` e codice ente SIA accettato anche come parametro URL).
- **Oggi (come il legacy):** il BFF non ricorda l'esito di `/cittadino/token` e `/cittadino/login`: un utente IRIDE non abilitato non vede la UI ma può chiamare le API. **Correzione concordata (SRS rev. 1.23):** dopo `/token` SUCCESSO e `/login` con operatore abilitato il BFF salva in `HttpSession` il CF dell'operatore; le altre API rispondono 403 se manca o se il CF dell'header IRIDE è diverso; `removeFromSession` invalida la sessione; il FE non cambia. Più istanze del BFF: sessione sticky sul bilanciatore (da chiedere a CSI) o cookie firmato. Protezione CSRF (SameSite=Strict o token). Il confronto tra `richiedente.codiceFiscale` e il CF dell'header è obbligatorio (SOLCONFIG SDI-01 V07, 18/11/2026).
- Profili: scorciatoie di sviluppo (CF semplice nel BFF, codice ente da URL nel backend) solo con `local`; profilo di default del backend rimosso.
- Da CSI (INT-09): indirizzo e credenziali LCCE per ambiente (LCCE di TEST è su RUPAR, non raggiungibile dalla VPN Exprivia); codici del profilo di configurazione (ST-16). Chiarito dalla documentazione del Configuratore (18/11/2026): SUCCESSO = operatore abilitato, profilo in `funzionalitaAbilitate`; per il collaudo serve un piano di test (PDT) con richiesta, risposta e schermata.
- Durata della sessione e comportamento al timeout.
- Verificare che CDU-01a sia nelle stime FE: nella prima lista del team FE mancava.
