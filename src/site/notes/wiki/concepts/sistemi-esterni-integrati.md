---
{"dg-publish":true,"permalink":"/wiki/concepts/sistemi-esterni-integrati/","title":"Sistemi Esterni Integrati","tags":["integrazione","soap","rest","aura","sia","notificatore","gestione-deleghe","pua","configuratore","lis","mf53","mf55","mf33"],"dg-note-properties":{"title":"Sistemi Esterni Integrati","aliases":["Sistemi Esterni Integrati"],"type":"concept","tags":["integrazione","soap","rest","aura","sia","notificatore","gestione-deleghe","pua","configuratore","lis","mf53","mf55","mf33"],"created":"2026-05-05","updated":"2026-12-18","sources":["2019-06-01-webservice-consenso-regionale-v03","2026-03-02-domande-srs-csi-v02","2026-09-22-ricognizione-endpoint-as-is","2026-09-25-riscontro-csi-domande-sviluppo","2026-10-21-deployment-diagram-as-is-csi","2026-11-23-passaggi-stato-consenso-csi","2026-11-23-risposte-csi-domande-funzionali","2026-11-24-revisione-be-deck-glossario"],"related":["[[Gestione Consensi - Applicativo]]","[[Architettura IaaS]]","[[CSI Piemonte]]","[[wiki/concepts/batch-processes\|Processi Batch — BATCH-01, BATCH-02, BATCH-03]]","[[GASP Salute]]","[[analysis-2026-05-14-risposte-mf-srs-v3|Risposte MF ai commenti CSI]]"]}}
---


# Sistemi Esterni Integrati

Sistemi esterni con cui [[wiki/concepts/gestione-consensi-applicativo\|Gestione Consensi - Applicativo]] si integra nel TO-BE. Tutti gestiti da [[wiki/entities/csi-piemonte\|CSI Piemonte]] o dalle ASR della Regione Piemonte.

---

## AURA — Anagrafe Unica Regionale Assistiti

| Aspetto                    | Dettaglio                                                            |
| -------------------------- | -------------------------------------------------------------------- |
| Gestore                    | [[wiki/entities/csi-piemonte\|CSI Piemonte]]                                       |
| Protocollo                 | SOAP + WS-Security UsernameToken (credenziali IRIS)                  |
| Credenziali                | IRIS — ✅ **incluse nei file di properties** (call CSI 20/07/2026)    |
| Uso                        | Ricerca assistito per codice fiscale (CDU-07, CDU-08 area Operatore) |
| Servizi invocati (MF53R52) | **FindProfiliAnagrafici** (`getProfiloSanitario` non usato, come nel vecchio back office: dev BE e decisione 24/11/2026)                   |
| Fallback                   | **NESSUNO** — vedi nota sotto                                        |
| WSDL                       | ✅ **Nessun servizio nuovo** — gli stessi già nei properties (call CSI 20/07/2026) |

> ✅ **Chiuso (call CSI 20/07/2026 — INT-01/ID-03):** CSI conferma che **non ci saranno nuovi servizi**, sono **sempre gli stessi già presenti nei file di properties**; le **credenziali IRIS per DEV** sono incluse. Niente da richiedere.

### Comportamento ricerca assistito (MF53R52, MF55R54)

> Il sistema invoca **FindProfiliAnagrafici** ~~+ **getProfiloSanitario**~~ di AURA (vedi la nota del 24/11 qui sotto). Se il CF non viene trovato → messaggio fisso: **«La ricerca con il filtro fornito non ha prodotto risultati»**. **Nessuna chiamata a SistemaTS.**
>
> 🆕 **24/11/2026 ([[wiki/sources/2026-11-24-revisione-be-deck-glossario\|dev BE]]):** la ricerca usa solo **FindProfiliAnagrafici**, come il vecchio back office; `getProfiloSanitario` non è usato e l'«ASR di appartenenza» non viene restituita, né oggi né nel vecchio sistema. Decisione 24/11/2026: si toglie dai risultati.

> ⚠️ **Eliminazione SistemaTS:** decisione MF55R54 elimina SistemaTS come fallback della ricerca assistito (CDU-07). SistemaTS non fa parte dell'integrazione del sistema Gestione Consensi TO-BE.

Conseguenza wiki: rimosso dal corpus dei sistemi integrati. La voce SistemaTS NON deve comparire nei diagrammi di contesto, nelle mappe di integrazione né nel modello dati.

---

## SIA ASR — Sistemi Informativi Aziendali delle ASR

Sistema bidirezionale — consumatore API REST e destinatario notifiche SOAP.

> 🆕 **[[wiki/docs/adr/ADR-027-architettura-senza-api-manager\|ADR-027]] (05/11/2026):** niente API Manager né OAuth2. CDU-15/16 non esposti in V1.0. CDU-17 e manutenzione: in V1.0 **solo l'operatore** da CDU-14. I REST per i SIA restano nel codice ma non sono esposti (proposta A+D del 06/11/2026, da confermare con CSI, ST-11). ~~Il SIA chiama in mutual TLS, come per `ConsprefService` (decisione dedotta).~~ Le righe sotto che citano APIMBBONE sono segnate ⛔. ⚠️ Meccanismo da rivedere: vedi il conflitto in [[wiki/docs/adr/ADR-027-architettura-senza-api-manager\|ADR-027]] (06/11/2026).

| Direzione | Protocollo | CDU/Batch | Stato |
|---|---|---|---|
| Inbound (SIA→Regionale) | REST OpenAPI 3.x — OAuth2 `client_credentials` via **API Manager CSI (APIMBBONE)** (07/2026) | CDU-15, CDU-16, **CDU-17 (snapshot)**, **servizi endpoint CRUD** | CDU-15/16: [[wiki/analyses/analysis-2026-05-06-openapi-cdu-15-16\|v0.1-DRAFT prodotta]], 5 TBD CSI; **CDU-17 rielaborato e confermato (call 20/07/2026)** — swagger da produrre ⛔ *superato (ADR-027)* |
| Outbound (Regionale→SIA) | SOAP AS-IS invariato — [[wiki/sources/2019-06-01-webservice-consenso-regionale-v03\|Specifica WebService ConsensoRegionaleAziendale v03 (AS-IS)]] | BATCH-01 (solo notifiche puntuali) | Contratto definito ✅ |

> ⚠️ **Conflict (23/11/2026):** riga Outbound «SOAP AS-IS invariato» (SRV-03 solo SI/NO, [[wiki/sources/2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c\|documento CPROL v02c]]); la [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|logica CSI V01]] notifica alle aziende i consensi annullati con valore NE, e la [[wiki/sources/2026-11-23-risposte-csi-domande-funzionali\|risposta CSI 2.3]] chiede gli stati anche sui servizi SOAP e REST verso cittadino e operatore. ✅ Risolto 27/11/2026 (ST-18 chiuso, [[wiki/docs/adr/ADR-028-macchina-stati-csi\|ADR-028]]): l'annullamento va alle aziende con SRV-04 (decisione Exprivia); l'accettazione di NE da parte delle aziende e gli stati su `ConsensoBeService` sono a carico di CSI.

**BATCH-03 push rimosso:** l'allineamento massivo per nuovo endpoint passa a modello PULL (CDU-17). Vedi [[wiki/concepts/alternativa-batch-03-pull\|Alternativa BATCH-03 — PULL CDU-17 (centro stella)]].

**Sicurezza outbound SOAP (BATCH-01):** ~~WS-Security X509, un certificato per ASR — richiederli in Sprint 0.~~ ✅ **Corretto 06/11/2026** ([[wiki/sources/2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c\|documento CPROL v02c]] §10.2): SSL Client Authentication (mutual TLS) con **un solo certificato**, uguale per tutte le ASR; truststore dei server ASR; timeout parametrico; messaggi e risposte tracciati in chiaro. ~~Certificato client e truststore da richiedere a CSI.~~ Superato: le notifiche partono firmate come nel vecchio sistema; certificati, keystore e configurazione TLS restano a cura di CSI (ST-11, 02/12/2026; conferma CSI 03/12/2026).

> ⚠️ **Conflict (06/11/2026):** la specifica v02c §10.2 dice mutual TLS con un solo certificato. Secondo la verifica del team di sviluppo sul codice, legacy e nuovo, le notifiche SRV-03/04 sono invece **firmate** (WS-Security), come i servizi in ingresso. Nel legacy c'è una configurazione di mutual TLS che il client delle notifiche non usa. Dai sorgenti non si vede se l'infrastruttura imposta un certificato client a livello di JVM. Alias del certificato di firma in produzione: `cert_test_2024`, da confermare. Da chiarire con CSI (ST-11), vedi [[wiki/docs/adr/ADR-027-architettura-senza-api-manager\|ADR-027]]. ~~Unresolved.~~ ✅ Risolto 02/12/2026: si replica il vecchio sistema (notifiche firmate); certificati e configurazione TLS di produzione a cura di CSI (ST-11).

**Sicurezza inbound REST:** OAuth2 Client Credentials via **API Manager APIMBBONE**; il Gateway inoltra al backend il **`codice_ente`** (isolamento per ente). **`cons_t_client_ente` fuori scope V1.0** (estensione futura). Vedi [[wiki/concepts/sicurezza-cdu-15-16\|Sicurezza CDU-15-16 — Modello Autorizzazione per Ente]]. ⛔ *Superato (ADR-027).*

**Rischi aperti:** ambiguità BATCH-01 WSDL + semantica SCADUTO AS-IS≠TO-BE. Vedi [[wiki/concepts/batch-processes\|Processi Batch — BATCH-01, BATCH-02, BATCH-03]].

### CDU-17 — Contratto SIA come Caller (modello PULL)

> ⛔ **Fuori dal flusso di sviluppo V1.0 (27/11/2026, [[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|risposte CSI]]):** CSI non chiede lo sviluppo dell'allineamento di un nuovo endpoint. Il pregresso lo migrano le ASR, come oggi, e CSI fa un export della base dati se un'azienda non può recuperarlo. Escono lo snapshot CDU-17 (pulsante «Scarica snapshot» in CDU-14, CSV, stati DA_ALLINEARE, IN_CORSO e COMPLETATO, blocco delle acquisizioni) e la manutenzione dell'endpoint (`IN_MANUTENZIONE`, BE-25). Resta la gestione del nuovo endpoint da back office (CDU-14). Il testo sotto resta come storia.

> ✅ **Rielaborato e confermato (call CSI 20/07/2026).** Diagrammi aggiornati: [[CDU-17_diagramma-sequenza\|CDU-17 — Allineamento PULL]] · [[Manutenzione-endpoint_diagramma-sequenza\|Manutenzione endpoint]]. Il SIA è **chiamante attivo** (confermato); i servizi transitano dall'**API Gateway APIMBBONE**. Oltre allo snapshot, sono esposti alle aziende i **servizi endpoint CRUD** (inserimento/modifica/eliminazione) e lo **scenario di manutenzione** (stato `IN_MANUTENZIONE`). Le operazioni della **web app** restano dirette (senza API Manager).

**Inversione del contratto:** nel modello PULL, SIA non è destinatario passivo ma **chiamante attivo**. Il sistema Gestione Consensi espone un endpoint REST paginato che SIA invoca per ottenere lo snapshot dei consensi.

**Flusso PULL (autoritativo):**

```
SIA ASR  →  PATCH /api/v1/endpoints/{endp_id}/stato-allineamento { IN_CORSO }   (blocco obbligatorio)
         →  loop: GET /api/v1/consensi/snapshot?codice_ente&codice_consenso&cursor&page_size
                        ↓  (via API Gateway APIMBBONE — codice_ente inoltrato)   ⛔ superato (ADR-027): in V1.0 solo operatore da CDU-14, REST non esposti (proposta A+D, ST-11); ⛔ 27/11/2026: snapshot fuori V1.0
         [EnteAuthorizationFilter → WHERE codice_ente]
                        ↓
         Gestione Consensi  →  200 { items[], next_cursor, has_more }
         →  PATCH .../stato-allineamento { COMPLETATO }   (sblocco)
         →  passo 5: SIA notifica alla webapp COMPLETATO + dati ultimo invio (canalità PULL-02)
```

**Parametri della chiamata snapshot SIA→Regionale:**

| Parametro | Tipo | Note |
|---|---|---|
| `codice_ente` | string | Codice ASR — **coerenza verificata contro il `codice_ente` inoltrato dal Gateway APIM** ⛔ *superato (ADR-027)* |
| `codice_consenso` | string | Sotto-tipologia di consenso in allineamento |
| `cursor` | string (opaco) | Cursore base64 per la pagina successiva (no offset) |
| `page_size` | int | Dimensione pagina (default 1000) |
| Authorization header | Bearer JWT | OAuth2 Client Credentials via API Manager APIMBBONE — stesso schema CDU-15/16 ⛔ *superato (ADR-027)* |

**Applicazione [[wiki/concepts/sicurezza-cdu-15-16\|EnteAuthorizationFilter]] su chiamata inbound:**

1. **Token** validato dall'**API Manager (Key Manager)**; il Gateway inoltra al backend il **`codice_ente`** (e il CF da Shibboleth) ⛔ *Superato (ADR-027).*
2. **Livello ente:** il repository forza `WHERE codice_ente = :authorizedEnte` (ente del Gateway) → SIA vede **solo** i consensi del proprio ente
3. In V1.0 **nessun lookup** su `cons_t_client_ente` (tabella fuori scope, estensione futura)

> ✅ **Gap chiuso (20/07/2026):** la capacità del SIA di chiamare (PULL-08) è confermata e il modello di sicurezza inbound è definito (isolamento su `codice_ente` del Gateway). **Resta da produrre lo swagger (OpenAPI) di CDU-17.**

**Differenze rispetto al modello PUSH (BATCH-03 AS-IS):**

| Aspetto | PUSH (AS-IS) | PULL (TO-BE CDU-17) |
|---|---|---|
| Iniziatore | Gestione Consensi (batch scheduler) | SIA ASR |
| Frequenza | Schedulata internamente | Definita da SIA (TBD con CSI) |
| Scope dati | Tutti i delta dal batch precedente | Delta da `from` timestamp |
| Autorizzazione | Interna — decidiamo noi cosa spedire | SIA chiede → noi filtriamo |
| Spec contratto | WSDL AS-IS disponibile ✅ | Modello confermato ✅ — **swagger (OpenAPI) CDU-17 da produrre** |

**Relazione SIA:** 1 a n — un'azienda ASR può avere **più sistemi** SIA. Se uno di questi è in manutenzione, CSI interrompe l'invio verso tutti i sistemi dell'azienda. Vedi [[wiki/concepts/batch-processes\|Processi Batch]] §Gestione Manutenzione ASR.

**Gap aperti prima di andare in produzione:**

| Gap | Responsabile | Stato |
|---|---|---|
| Swagger (OpenAPI) CDU-17 (endpoint, payload, error codes, passo 5, endpoint CRUD, manutenzione) | Exprivia + CSI | 🟠 **Residuo attivo** |
| ~~Conferma che SIA supporta chiamate PULL attive~~ | CSI Piemonte | ✅ Confermato (PULL-08, call 20/07/2026) |
| `EnteAuthorizationFilter` per caller esterno | Exprivia | ✅ Definito — isolamento su `codice_ente` del Gateway |
| Security scheme CDU-17 nello YAML OpenAPI | Exprivia | 🟠 Da aggiungere nello swagger CDU-17 |
| Frequenza di polling SIA (SLA snapshot) | CSI Piemonte | ⚪ Da precisare (non bloccante) |

---

## Notificatore UNP — User Notification Platform

| Aspetto           | Dettaglio                                                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Gestore           | [[wiki/entities/csi-piemonte\|CSI Piemonte]]                                                                                               |
| Protocollo        | REST                                                                                                                         |
| Canali supportati | Email, push, AppIO                                                                                                           |
| Uso               | V1.0: notifica al cittadino dei consensi ANNULLATI (BATCH-02); nessuna chiamata separata di verifica preferenze. «Notifiche generiche» fuori V1.0, nessun caso d'uso ([[wiki/sources/2026-10-22-domande-dev-be-unp-cdu-02-08\|BE-09/BE-10, 22/10/2026]]). Conferma rilascio consenso via Notificatore di Deleghe, che è lo stesso `notify-mb` (INT-10 chiuso il 20/11/2026) |
| Documentazione    | gitlab.csi.it/user-notification-platform/unpdocumentazione                                                                   |

---

## Notificatore di Deleghe (MF33R31) — distinto da UNP

> 🆕 **18/12/2026 (CSI, [[wiki/sources/2026-12-18-commenti-csi-deck-v3\|2026-12-18-commenti-csi-deck-v3]]):** il «Notificatore di Deleghe» non esiste: il servizio è il **Notificatore cittadini** (`notify-mb`), che invia notifiche a tutti i servizi online (SoL). Nelle pagine resta il nome storico.

> ✅ **Chiarito (call CSI 06/08/2026):** componente **AS-IS legacy, riciclato** — nessun nuovo sviluppo richiesto. Aggiorna la riga "❌ Da richiedere" precedente in §Stato approvvigionamento sotto.

| Aspetto     | Dettaglio                                                                    |
| ----------- | ---------------------------------------------------------------------------- |
| Gestore     | [[wiki/entities/csi-piemonte\|CSI Piemonte]]                                               |
| Uso         | **Notifica al cittadino post-acquisizione consenso**                   |
| Timing      | Parte **SOLO dopo conferma notifica aziende** (BATCH-01, stato = COMPLETATO) |
| Distinzione | ~~Servizio separato dall'UNP — non confondere~~ 🆕 stesso servizio `notify-mb` (INT-10, 20/11/2026) |
| Sviluppo    | **AS-IS legacy, riciclato — nessun nuovo sviluppo** (call CSI 06/08/2026)    |

> ⚠️ **Conflict (21/10/2026, precisato):** nel legacy c'è **un solo notificatore**, `notify.csi.it/notify-mb` («Notificatore Regionale», documentazione UNP), usato da `consprefnotifica` per confermare al cittadino l'invio alle aziende. Nessun client separato per un «Notificatore di Deleghe». CSI (06/08/2026) lo dà come legacy riciclato. Da chiedere: sono lo stesso servizio? ~~Unresolved — INT-10~~, [[wiki/docs/adr/ADR-012-notificatore-deleghe-post-completato\|ADR-012]]. Nel codice nuovo oggi c'è solo il client UNP di BATCH-02; l'avviso post-acquisizione non è ancora sviluppato. **22/10/2026:** il dev BE conferma che `notify-mb` (`/api/v1/topics/messages`, token in `x-authentication`) è la stessa API del client UNP di BATCH-02, quindi l'avviso si può fare riusando quel client; l'identità con il «Notificatore di Deleghe» la conferma solo CSI ([[wiki/sources/2026-10-22-domande-dev-be-unp-cdu-02-08\|fonte]]). ✅ **Risolto 20/11/2026 (INT-10):** un collega Exprivia che ha lavorato su un altro progetto CSI conferma che il Notificatore di Deleghe è `notify-mb`; l'avviso riusa il client già sviluppato.

> ⚠️ **Importante:** ~~Notificatore di Deleghe ≠ Notificatore UNP.~~ UNP per la notifica ANNULLATO di BATCH-02 (unico uso V1.0); Notificatore di Deleghe per la conferma al cittadino a valle dell'acquisizione consenso. Decisione formalizzata in [[wiki/docs/adr/ADR-012-notificatore-deleghe-post-completato\|ADR-012]]. 🆕 **Superato 20/11/2026 (INT-10):** il Notificatore di Deleghe è `notify-mb`, lo stesso servizio dell'UNP. Cambia solo l'uso: notifica ANNULLATO da BATCH-02, conferma al cittadino dopo COMPLETATO da BATCH-01.

---

## Gestione Deleghe ❌ OUT (FE e BE)

> ✅ **Chiuso (mail CSI 25/09/2026, DEV-02):** la gestione delle Deleghe **non è in questo perimetro**. Il backend **non interroga** Gestione Deleghe: riceve in input il **CF del delegato** che opera per il cittadino. Nessuna integrazione da migrare né da costruire. Supera il banner "BE IN" del 22/09/2026 e chiude il conflict sotto. Fonte: [[wiki/sources/2026-09-25-riscontro-csi-domande-sviluppo\|Riscontro CSI 25/09/2026]].
>
> Residuo non bloccante: quale servizio riceve il CF del delegato, con quale nome di campo, e se va persistito.

> 🔴 **Frontend fuori perimetro** (call CSI 06/08/2026, [[wiki/docs/adr/ADR-021-perimetro-solo-operatore\|ADR-021]]) — l'uso documentato parte dal pulsante "Deleghe" della Webapp Cittadino (MF20R19), interfaccia che non sviluppiamo.
>
> ⚠️ **Integrazione in perimetro** (precisato 22/09/2026): `getDelegantiService` è una chiamata **server-side**, servita dal backend che questo progetto rifà. Va quindi **migrata a iso-funzionalità**. Componente AS-IS legacy già integrato — nessun nuovo sviluppo, ma è un vincolo di non-regressione, non una sezione storica.

| Aspetto            | Dettaglio                                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------------------------- |
| Protocollo         | SOAP                                                                                                            |
| Operazione SOAP    | **`getDelegantiService`**                                                                                       |
| Routing            | **via API-Piemonte** (API Manager) — non chiamata diretta                                                       |
| Accreditamento     | Tramite **portale API-Piemonte** (richiesto da Exprivia a CSI)                                                  |
| Uso                | Verifica deleghe familiari — cittadino che opera per conto di un delegante (pulsante "Deleghe" webapp, MF20R19) |
| WSDL               | ✅ **Già integrato — nulla da fare** (call CSI 20/07/2026)                                                       |
| Stato produzione   | Scenario delegante già attivo in produzione (MF22R21)                                                           |

> ✅ **Chiuso (call CSI 20/07/2026 — INT-02):** l'integrazione con Gestione Deleghe (`getDelegantiService` via API-Piemonte) è **già integrata, non c'è nulla da fare**. Cadono l'accreditamento portale e la firma del token come punti aperti.
>
> ✅ **Riconfermato (call CSI 06/08/2026):** componente **AS-IS legacy, riciclato integralmente** — nessun nuovo sviluppo richiesto, indipendentemente dal perimetro di scope.
>
> 🔴 **Precisato 22/09/2026:** "riciclato integralmente" va letto come **da riportare funzionante sul nuovo stack**, non come "non ci riguarda". Il consumatore (Webapp Cittadino) resta attivo sul backend nuovo. Vedi banner di sezione.

> ✅ **Conflict risolto 25/09/2026.** Il WSDL era un file isolato nella cartella `docs`, senza classi generate né riferimenti nel build: integrazione mai realizzata. CSI ha poi dichiarato Deleghe fuori perimetro (DEV-02). Il testo sotto resta come registro.
>
> ~~⚠️ **Conflict — aperto 22/09/2026. Integrazione dichiarata esistente dal committente, non trovata nel sorgente.**~~
>
> - **[[wiki/entities/csi-piemonte\|CSI Piemonte]]** (call 20/07/2026, INT-02; riconfermato 06/08/2026): l'integrazione con Gestione Deleghe via API-Piemonte è **«già integrata, non c'è nulla da fare»**, componente legacy da riciclare.
> - **Riscontro sviluppo Exprivia** ([[wiki/sources/2026-09-22-ricognizione-endpoint-as-is\|ricognizione AS-IS 22/09/2026]]): nel repo `consprefboweb` è presente il **contratto WSDL** `DelegheCittadiniService` (`getDeleganti`, `getDelegati`, `saveDelegati`, …), ma **nessuna classe lo implementa — non esiste un client verso quel servizio**.
>
> **Se il riscontro è confermato, il flusso Deleghe non ha comportamento AS-IS da preservare: è sviluppo nuovo, non migrazione a iso-funzionalità.** Impatto diretto su stime e piano di test.
>
> **Stato:** da verificare con CSI. Richiesto al fornitore un dettaglio dirimente: se il WSDL sia accompagnato da **classi stub generate (JAX-WS) rimaste inutilizzate** — integrazione sviluppata e poi dismessa — oppure sia un **file di contratto isolato** senza codice intorno — integrazione mai realizzata.
>
> **Indicazione data al fornitore il 22/09/2026:** nessuno sviluppo su questo flusso fino a chiarimento.
>
> Non modifica il perimetro: il pulsante "Deleghe" resta frontend cittadino (fuori scope), `getDelegantiService` resta chiamata server-side (in scope). Cambia solo la **natura dell'attività**: costruzione anziché migrazione.

**Flusso di integrazione (da immagine DelegheApi — verbale 11/06/2026):**

```
Gestione Consensi  →  getDelegantiService  →  API-Piemonte  →  DelegheApi
                                              (accred. portale)
```

> Questo è il pattern "bridge API Manager" menzionato nel verbale 11/06/2026. Gestione Consensi sarà accreditata sul portale API-Piemonte; la chiamata transita per l'API Manager che poi raggiunge DelegheApi. Il meccanismo di firma del token usato da API-Piemonte è ancora punto aperto (vedi [[wiki/concepts/sicurezza-cdu-15-16\|Sicurezza CDU-15-16]] §1.2).

Variante errore [PROPOSTA]: se il servizio non risponde, il sistema impedisce la selezione del delegante e mostra avviso. Il cittadino opera solo per sé stesso.

---

## LIS — Laboratorio (integrazione BE esistente, MF3R1/MF4R1 — rivisto ADR-020)

> ⚠️ **Rivisto (call CSI 06/08/2026, chiude INT-03):** LIS **non è un canale di acquisizione UI dedicato**. CSI ha chiarito che, sui nuovi sviluppi funzionali e non funzionali, **non esiste un terzo canale di acquisizione consensi** — l'acquisizione presso LIS (e sistemi analoghi come RIS) avviene tramite un'**integrazione BE già presente nel codice sorgente AS-IS**. Attività TO-BE: individuare, verificare e migrare tale integrazione al nuovo stack. Vedi [[wiki/docs/adr/ADR-020-lis-integrazione-be-esistente\|ADR-020]] (supersede [[wiki/docs/adr/ADR-017-lis-terzo-canale\|ADR-017]]).

| Aspetto | Dettaglio |
|---|---|
| Funzione | Acquisizione/sincronizzazione consenso presso il laboratorio, via integrazione backend |
| Integrazione | **SOAP `ConsprefService`**, lo stesso servizio delle aziende (verifica su dati TEST, 21/10/2026: LIS TO3, TO5, CN1, TO4). Nessuna integrazione separata; conferma su produzione a CSI |
| Diagramma di contesto | **2 canali di acquisizione** (Cittadino, Operatore); LIS compare come sistema esterno integrato, non come canale |

Nota: l'acronimo LIS resta da chiarire formalmente con CSI, ma non è più bloccante per la progettazione (non blocca più INT-03, chiuso il 06/08/2026).

---

## Configuratore Regionale / PUA

> ✅ **Chiarito ([[wiki/sources/2026-10-28-call-csi-analisi-dubbi\|call CSI 28/10/2026]]):** **due profili** di Back Office in PUA/Configuratore: operatore di sportello (già censito, CDU-06÷CDU-11) e profilo di configurazione (nuovo, CDU-12÷CDU-14; nome definito da CSI). Torna valida l'ipotesi dei "2 profili operatore" che il 06/08/2026 era stata corretta in profilo unico. Storico del 06/08: ~~**un solo profilo Operatore** (CDU-01a, CDU-05, CDU-07÷CDU-14)~~. Nota originaria, mai univoca: "2 profili operatore" (Operatore Sanitario/Amministrativo + Back Office, o Operatore + Amministratore a seconda del documento — nomenclatura mai stata univoca in wiki).

| Sistema | Funzione | Profilo utente |
|---|---|---|
| PUA (Punto Unico di Accesso) | Autenticazione operatore | RUPAR / IRIDE |
| Configuratore Regionale | Censimento applicazioni e profili operatore; token del PUA verificato con `getTokenInformation2` (LCCE) | **2 profili** (sportello CDU-06÷11, configurazione CDU-12÷14; call 28/10/2026) |

> **Nota MF7R5:** Cittadino **NON** è profilo applicativo del Configuratore — accede via webapp dedicata SPID/CIE (comunque fuori scope, [[wiki/docs/adr/ADR-021-perimetro-solo-operatore\|ADR-021]]). Configuratore gestisce il profilo operatore.

Registrazione app PUA (**2 profili**: sportello e configurazione, call CSI 28/10/2026; il 06/08/2026 era "1 profilo") da richiedere a [[wiki/entities/csi-piemonte\|CSI Piemonte]] in Sprint 0 ❌.

**Servizio PUA post-autenticazione:** dopo il login via PUA, il backend invoca `getTokenInformation2` per leggere il profilo dell'operatore autenticato e adattare dinamicamente l'interfaccia (mostra solo sezioni/CDU abilitati per quel profilo). Un operatore può essere abilitato a entrambi i profili contemporaneamente. 🆕 20/11/2026: dipende da quali ruoli CSI associa a ciascun profilo nel Configuratore (`Ruoli_Profili`, vedi ID-02 e ST-16).

> 🔵 **Deployment AS-IS (21/10/2026):** `consprefboweb` chiama **LCCE** `https://be-lcce-rupar.isan.csi.it/lccews/TokenInformationService`. Dal nome è il servizio che espone `getTokenInformation2`. Da confermare con CSI (INT-09). Fonte: [[wiki/sources/2026-10-21-deployment-diagram-as-is-csi\|Deployment diagram AS-IS]].

> ✅ **Documentazione del Configuratore (18/11/2026):** LCCE è il servizio del Configuratore che verifica il token del PUA (SOAP `getTokenInformation2` o REST `/login/token-information2`), server-to-server con credenziali nella configurazione dell'applicazione, senza API Manager; il PDF indica basic auth (HTTP nel perimetro CSI, HTTPS da RUPAR) solo per il REST, per il SOAP non lo dice: da confermare con CSI (INT-09). Il token è monouso; `ipBrowser` deve essere l'IP del browser dell'operatore; il CF restituito va confrontato con l'header Shibboleth. Oggi CONSPREF ha un solo profilo (`CONSPREF_WA`); il profilo di configurazione si chiede con il template v02. Fonte: [[wiki/sources/2025-06-13-solconfig-specifiche-integrazione\|SOLCONFIG SDI-01 V07]].

---

## APISAN (AS-IS, da chiarire)

Attore che nel [[wiki/sources/2026-10-21-deployment-diagram-as-is-csi\|deployment diagram AS-IS]] chiama `consprefbe` in **HTTP:80** sull'Apache BE `ap3-be-conspref.site01`, senza bilanciatore, in SG-RUP. Il cittadino non compare come attore nel diagramma: l'ipotesi è che la Webapp Cittadino raggiunga il backend tramite APISAN. Se confermato, il contratto APISAN→`consprefbe` è un vincolo di non-regressione ([[wiki/docs/adr/ADR-021-perimetro-solo-operatore\|ADR-021]], INT-06). Domanda aperta: **INT-08**.

> 🔵 **Riscontro team di sviluppo (21/10/2026):** APISAN è un prodotto CSI, lato server di SANSOL. La Webapp Cittadino passa da APISAN e usa il **SOAP `ConsensoBeService`**, non REST. Nel TO-BE va ripristinato con lo stesso contratto. Fonte: [[wiki/sources/2026-10-21-riscontro-dev-deployment-to-be\|Riscontro dev sul deployment TO-BE]].
>
> ✅ **Conflict risolto (21/10/2026):** la [[wiki/sources/2026-09-22-ricognizione-endpoint-as-is\|ricognizione del 22/09]] copriva solo le API REST di `consprefboweb`. `consprefbe-web` espone due SOAP, `ConsprefService` e `ConsensoBeService` (WSDL TEST, 10 operazioni); l'audit `csi_log_audit` su TEST registra ~41.000 chiamate `id_app = SANSOL` dal 2019. Contratto cittadino = SOAP `ConsensoBeService`, [[wiki/docs/adr/ADR-025-contratto-cittadino-soap-consensobeservice\|ADR-025]]. Resta solo la conferma CSI.
>
> 🆕 **Call CSI 05/11/2026:** `ConsprefService` (servizio verso le aziende) resta invariato, WSDL fermo. `ConsensoBeService` (servizio del cittadino) potrebbe essere rivisto o sostituito dai REST del back office: la decisione arriva dopo lo swagger, vedi [[wiki/docs/adr/ADR-025-contratto-cittadino-soap-consensobeservice\|ADR-025]]. Fonte: [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|2026-11-05-call-csi-analisi-dubbi]].
>
> ✅ **Chiuso (mail Exprivia del 16/11/2026, confermata da CSI):** resta il SOAP `ConsensoBeService` via APISAN, con adeguamenti minimi del contratto; restano i due motori dell'AS-IS, con i componenti comuni condivisi con l'operatore. `ConsprefService` e le notifiche alle aziende restano invariati. Il REST si usa solo tra il BFF della Webapp Operatore e il backend. Vedi [[wiki/docs/adr/ADR-025-contratto-cittadino-soap-consensobeservice\|ADR-025]].

---

## Mappa integrazioni sintetica (aggiornata)

```
[Cittadino] → GASP Salute (SAML2) → Webapp Cittadino SANSOL        ❌ OUT — GASP non arriva al BE (dev BE 21/10/2026)
[Operatore] → PUA/Configuratore Regionale → Webapp Operatore        ✅ IN — unico FE sviluppato
[Cittadino] → APISAN (CSI, SANSOL) → rconsprefbe, SOAP ConsensoBeService   🔵 riscontro dev 21/10 (INT-08)
                              ↓
[Applicativo Gestione Consensi]  ← backend UNICO: serve entrambe le webapp, interamente in perimetro
        ├─ AURA              (SOAP/IRIS) — FindProfiliAnagrafici
        ├─ LCCE TokenInformationService — profilo operatore post-login PUA (AS-IS, INT-09)
        ├─ Gestione Deleghe  ❌ OUT — nessuna chiamata dal BE; il BE riceve il CF del delegato (CSI 25/09/2026)
        ├─ SIA ASR / aziende federate (SOAP inbound /services/ConsprefService) — mantenuto, canalità esistente (CSI 25/09/2026)
        ├─ Notificatore Deleghe (REST?) — conferma post-acquisizione al cittadino
        ├─ Notificatore UNP  (REST) — notifica ANNULLATO (BATCH-02)
        ├─ SIA ASR           (SOAP outbound) ← BATCH-01 notifiche puntuali
        ├─ SIA ASR           (REST inbound) ← CDU-15, CDU-16 [spec v0.1-DRAFT]
        ├─ SIA ASR           (REST inbound via API Manager) ← CDU-17 PULL snapshot [✅ confermato 20/07 — swagger da produrre]  ⛔ superato (ADR-027): in V1.0 solo operatore da CDU-14, REST non esposti (proposta A+D, ST-11); ⛔ 27/11/2026: snapshot fuori V1.0
        └─ LIS (e analoghi es. RIS) — via SOAP ConsprefService, come le aziende [ADR-020, verificato su TEST 21/10/2026]
```

> Nota: LIS **non** è più un ramo di accesso UI (`[Cittadino c/o LIS] → operatore LIS → Webapp Operatore`) come da ADR-017 originario — è un'integrazione lato backend, elencata sotto l'applicativo Gestione Consensi al pari degli altri sistemi esterni. Vedi [[wiki/docs/adr/ADR-020-lis-integrazione-be-esistente\|ADR-020]].

---

## Stato approvvigionamento Sprint 0

| Sistema                  | Cosa serve                                                                        | Stato                                                                                                                                    |
| ------------------------ | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| AURA                     | Credenziali IRIS + WSDL (FindProfiliAnagrafici)              | ✅ Nei properties (call 20/07/2026) — nessun servizio nuovo                                                                               |
| SIA ASR                  | AS-IS: certificati X509 dei sistemi ASR verificati da ConsprefService (WS-Security, nessun legame certificato → azienda nel codice); verso le ASR certificato client unico in mutual TLS secondo la specifica, ma nel codice le notifiche sono firmate (si replica il vecchio sistema, ST-11 chiuso il 02/12) / credenziali OAuth via APIMBBONE (TO-BE)   | ✅ A cura di CSI, come oggi (ST-11, 03/12/2026) · TO-BE gestito da APIM ⛔ *superato (ADR-027)* |
| Gestione Deleghe ❌ OUT   | WSDL                                                                              | ⚪ Non necessario — **fuori perimetro FE e BE** (CSI 25/09/2026, DEV-02): il BE riceve solo il CF del delegato                             |
| Notificatore di Deleghe  | API + integration spec                                                            | ✅ **AS-IS legacy, riciclato — nessun nuovo sviluppo** (call CSI 06/08/2026; era "❌ Da richiedere" prima di questa call, distinta da UNP) |
| Notificatore UNP         | Già documentato — gitlab.csi.it                                                   | ✅ Riferimento disponibile; token di test dato da CSI il 17/11/2026; quello di produzione è in carico a CSI (BE-24, 24/11)                                                                                                                |
| PUA                      | Registrazione **2 profili** (sportello, configurazione; call CSI 28/10/2026 — il 06/08/2026 era "1 profilo") | ❌ Da richiedere                                                                                                                      |
| LIS (e analoghi es. RIS) | Nessuna integrazione dedicata: usano `ConsprefService` | ✅ Verificato su TEST (21/10/2026); conferma produzione a CSI |
| GASP Salute ❌ OUT        | ~~Documentazione protocollo OIDC/SAML2~~                                          | ⚪ Non più necessario — fuori scope di sviluppo (ADR-021, 06/08/2026)                                                                     |
| SistemaTS                | —                                                                                 | ⛔ **NON integrato** (decisione MF55R54)                                                                                |

---

## ADR correlati

| ADR | Decisione |
|---|---|
| [ADR-009](ADR-009-eliminazione-sistemats.md) | Eliminazione SistemaTS dall'integrazione |
| [ADR-012](ADR-012-notificatore-deleghe-post-completato.md) | Notificatore di Deleghe ≠ Notificatore UNP, post-COMPLETATO |
| [ADR-014](ADR-014-apache-cxf-soap-client.md) | Apache CXF client SOAP (AURA, Deleghe, SIA outbound) |
| [ADR-021](ADR-021-perimetro-solo-operatore.md) | Perimetro progetto: solo Webapp Operatore — Gestione Deleghe/GASP fuori scope |
| [ADR-020](ADR-020-lis-integrazione-be-esistente.md) | LIS/RIS integrazione BE esistente (supersede [ADR-017](ADR-017-lis-terzo-canale.md)) |
