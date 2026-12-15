---
{"dg-publish":true,"permalink":"/riassunto/be-cittadino-cdu-01b-02-03-04/","dg-note-properties":{}}
---

# Backend area Cittadino — CDU-01b, CDU-02, CDU-03, CDU-04 (e CDU-06 lato cittadino)

**Perimetro:** FE ❌ (la Webapp Cittadino esiste, non si tocca) · BE ✅ da migrare **a iso-funzionalità** — Riferimenti: SRS v10 §4.2 (nota contratto Web App Cittadino), §6.1÷6.4, §6.6; ADR-010, ADR-021 (precisazione 22/09/2026), ADR-022, **ADR-025**; riscontro CSI 25/09/2026; risposte al dev BE del 22/10/2026 (BE-11÷BE-15).

## Cosa significa per lo sviluppo

Il backend è **unico**: serve la Webapp Operatore (nuova) e la Webapp Cittadino (esistente, SANSOL). La Webapp Cittadino non passa dal Back Office: chiama direttamente il backend tramite **APISAN** (prodotto CSI, lato server di SANSOL) sul servizio **SOAP `ConsensoBeService`** (ADR-025, 21/10/2026).

Il contratto da preservare è quindi il **WSDL di `ConsensoBeService`**, esposto da `rconsprefbe` con adeguamenti minimi (ADR-025, revisione chiusa il 16/11/2026, confermata da CSI). Non c'è interfaccia da progettare e non c'è una versione REST dei servizi cittadino in V1.0.

Restano i due motori dell'AS-IS: il motore legacy serve il cittadino, l'ALG02 l'operatore e le aziende; i componenti comuni (verifica AURA, storicizzazione, coda notifiche, audit; blocchi di allineamento e manutenzione fuori V1.0 dal 27/11) sono gli stessi. Cambia la tracciatura (`fonte_id` cittadino, `login_operazione` = CF dell'utente autenticato, `cf_delegato` se in delega).

## Il contratto `ConsensoBeService`

- WSDL di TEST: **10 operazioni**. Un'undicesima, `inserisciInformativa`, è commentata anche nel legacy.
- Dall'audit del legacy (`csi_log_audit`, dati di TEST, ~41.000 chiamate `id_app = SANSOL` dal 2019) SANSOL ne usa **9**: consulta consenso, informativa, codifiche, notifiche, inserisci, modifica. Non usa `consultaProfilo`, chiamata solo dal Back Office AS-IS (BE-12).
- Si espone comunque il WSDL completo: è il riferimento di non regressione per design e collaudo.
- `ConsprefService` (SOAP, aziende federate e LIS) è un servizio distinto, anch'esso mantenuto (DEV-03).

## I quattro CDU in breve

| CDU | Cosa fa lato cittadino | Equivalente operatore | Logica BE |
|---|---|---|---|
| **01b** Accesso | SPID/CIE tramite GASP Salute, che si chiude su SANSOL/APISAN. Il cittadino può operare per sé o per un delegante | CDU-01a | Nessuna integrazione GASP, Shibboleth o SAML nel backend: solo **basic authentication** del servizio. Nella richiesta SOAP arrivano il codice del chiamante (SANSOL), il CF dell'utente autenticato e i CF di cittadino ed eventuale delegato. Il CF è verificato su AURA |
| **02** Consultazione | Cruscotto dei propri consensi | CDU-08 | Stesso dominio del cruscotto operatore. Il BE restituisce quello che restituisce il legacy (lista piatta): il raggruppamento è del FE cittadino (BE-15) |
| **03** Rilascio | Nuovo consenso con presa visione dell'informativa. ~~Se `online = false` non è esprimibile online~~ Il flag `online` non limita il canale del cittadino: il contratto non lo porta e il servizio accetta il consenso, come oggi (15/12/2026) | CDU-09 | ALG01/ALG02 identici a CDU-09, con la fonte del canale cittadino. Avviso al cittadino dopo `COMPLETATO`: vedi INT-10 |
| **04** Modifica | Cambio valore e riespressione dopo l'annullamento (ANN; lo SCADUTO da riaccettare non esiste più, logica CSI 23/11/2026) | CDU-10 + CDU-11 | Operazioni di modifica di `ConsensoBeService` sull'algoritmo canonico di storicizzazione. Il comportamento dei pulsanti è della Webapp Cittadino, fuori perimetro. Stati da esporre anche sul SOAP (risposta CSI 2.3; a carico di CSI, 27/11) |
| **06** Scarico informativa | Informativa del consenso | CDU-06 (operatore) | Stesso servizio di dominio; lato cittadino passa da `ConsensoBeService`. Al cittadino il servizio passa gli indirizzi web pubblici di PDF e testo (sito fsepiemonte.it), come per le informative migrate. Per le informative nuove li pubblica CSI e li registra sul database (15/12/2026). Il campo del testo è lo stesso che il form dell'operatore mostra, quindi per le informative nuove l'operatore vede l'indirizzo al posto del testo, come già per le migrate (nessuno sviluppo, 15/12/2026) |

## Vincoli da rispettare

- **Contratto invariato** verso la Webapp Cittadino, errori compresi: gli errori seguono gli stessi casi del back office (DEV-04, 03/12/2026) nel formato di errore SOAP di oggi.
- **Consenso regionale (03/12/2026):** si salva con un record per ogni ASR collegata e si notifica, come dalla webapp operatore; senza aziende collegate non si salva (BE-05). Il cittadino vede un solo consenso regionale. Nelle notifiche il regionale porta il codice dell'azienda destinataria; senza aziende collegate si restituisce CONS.R10 («Sottotipo consenso non previsto:») (03/12/2026). Variazioni e revoche scrivono il record per tutte le aziende collegate in quel momento; per un'azienda collegata dopo l'espressione è la prima espressione, notificata con SRV-03 (04/12/2026). Consultazione con 999: ~~va bene il comportamento di oggi~~ oggi per i regionali registrati sulle aziende collegate risponde «Non esistono occorrenze»; funzionano solo i migrati ancora sulla 999 (verifica del dev BE, 15/12/2026). Piccolo sviluppo deciso il 15/12/2026: con 999 il servizio cerca il regionale su qualunque azienda collegata e lo restituisce una sola volta, mostrato come 999, come già fa con un'azienda collegata. Il risultato resta quello di prima anche dopo l'adeguamento dei migrati da parte di CSI (DEV-07); contratto invariato.
- **Deleghe fuori perimetro**: il BE non chiama Gestione Deleghe e non verifica la delega (verificata a monte). Riceve il CF del delegato nella richiesta SOAP e lo registra in `cons_t_consenso.cf_delegato` (DEV-02, BE-13). Il nome del campo è quello del WSDL.
- Flag `verificaAura` di `consultaConsensoBe`: il legacy non lo legge mai e verifica **sempre** su AURA. Il nuovo servizio mantiene il campo e lo stesso comportamento (BE-14).
- Nessun blocco di allineamento o manutenzione in V1.0 (27/11); stessa scrittura della coda notifiche.
- Il motore di storicizzazione, la coda notifiche e i dati del form (`valori_ammessi`, parametri) sono **gli stessi** dei CDU operatore: nessuna duplicazione di logica.

## Come svilupparlo

1. Esporre `ConsensoBeService` da `rconsprefbe` con lo stesso WSDL (stack JAX-WS/CXF lato server).
2. Implementare le operazioni delegando ai service di dominio comuni (consultazione, storicizzazione, informativa).
3. Configurare la basic authentication del servizio come nell'AS-IS.
4. Test di non regressione sul WSDL di TEST e sulle operazioni rilevate nell'audit.

## Punti aperti

- Conferma CSI che APISAN/SANSOL sia l'unico consumatore esterno di `ConsensoBeService` e che il WSDL di TEST coincida con quello di produzione (INT-06/INT-08).
- Canale TO-BE APISAN → `rconsprefbe`: oggi HTTP:80 senza bilanciatore, da ridefinire con CSI per TLS e bilanciamento (INF-05).
- Avviso al cittadino dopo `COMPLETATO`: Notificatore di Deleghe = `notify-mb` (INT-10 chiuso il 20/11/2026).
- Valore AS-IS di `fonte_id` per il canale cittadino.
