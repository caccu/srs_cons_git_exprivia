---
{"dg-publish":true,"permalink":"/wiki/docs/adr/adr-027-architettura-senza-api-manager/","title":"Architettura TO-BE senza API Manager — autenticazione per canale","tags":["sicurezza","architettura","api-manager","chiave-condivisa","mutual-tls","cdu-15","cdu-16","cdu-17"],"dg-note-properties":{"adr":27,"title":"Architettura TO-BE senza API Manager — autenticazione per canale","status":"accepted","date":"2026-11-05","deciders":["CSI Piemonte (Tommaso Ruggiero)","Exprivia (Marco Forneris, team di sviluppo)"],"supersedes":["ADR-004","ADR-005"],"superseded-by":[],"tags":["sicurezza","architettura","api-manager","chiave-condivisa","mutual-tls","cdu-15","cdu-16","cdu-17"],"related_wiki":["[[2026-10-28-call-csi-analisi-dubbi|Call CSI 28/10/2026]]","[[2026-11-05-call-csi-analisi-dubbi|Call CSI 05/11/2026]]","[[sicurezza-cdu-15-16|Sicurezza CDU-15/16]]","[[alternativa-batch-03-pull|Alternativa BATCH-03 — PULL CDU-17]]","[[sistemi-esterni-integrati|Sistemi Esterni Integrati]]","[[architettura-iaas|Architettura IaaS]]"],"sources":["2026-10-28-call-csi-analisi-dubbi","2026-11-05-call-csi-analisi-dubbi"]}}
---


# ADR-027: Architettura TO-BE senza API Manager — autenticazione per canale

## Status

`accepted`: proposta di Exprivia nella call CSI del 28/10/2026, approvata da CSI nella call del 05/11/2026 (Tommaso Ruggiero: «Nessun API Manager. Mi confermate?» «Sì»). Supersede [[wiki/docs/adr/ADR-004-no-api-gateway\|ADR-004]] (già parzialmente superato dal verbale dell'11/06/2026) e [[wiki/docs/adr/ADR-005-sicurezza-cdu-15-16\|ADR-005]] (OAuth2 tramite API Manager).

## Context

- Dal verbale dell'11/06/2026 i fruitori TO-BE dovevano passare dall'API Manager CSI (APIMBBONE): token OAuth2 `client_credentials`, gateway con rate limiting, codice fiscale ed ente inoltrati in header ([[wiki/docs/adr/ADR-005-sicurezza-cdu-15-16\|ADR-005]], [[wiki/concepts/sicurezza-cdu-15-16\|sicurezza-cdu-15-16]]).
- Nella [[wiki/sources/2026-10-28-call-csi-analisi-dubbi\|call del 28/10/2026]] CSI ha rilevato che oggi non ci sono fruitori esterni. L'unico B2B è con le aziende, via SOAP con certificati.
- Nella stessa call CDU-15, CDU-16 e CDU-17 sono stati considerati servizi interni. L'API Manager servirebbe solo se un'azienda cambiasse un consenso dall'esterno, cosa che non avviene: cambiano solo PUA (operatore) e cittadino.
- Nella [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|call del 05/11/2026]] CSI ha confermato il disegno: stessi server e stesso database, nessun API Manager.
- Il 16/11/2026 CSI ha osservato che l'API Manager non è mai stato richiesto. Nella mail del 16/11 Exprivia ha ricostruito l'origine: non è mai servito ai collegamenti esistenti, ma è entrato nel disegno come possibile canale per nuovi fruitori esterni dopo la riunione dell'11/06/2026 (il verbale non è più in `raw/`). Il team BE conferma (17/11/2026) che l'API Manager non è integrato su nessun CDU.

## Decision

**Nessun API Manager e nessun OAuth2 nel TO-BE V1.0.** Autenticazione per canale:

- **Webapp Operatore:** Angular e BFF (`rconsprefboweb`). Login via IRIDE/Shibboleth, abilitazione LCCE. Tra BFF e backend si usa una chiave condivisa (riscontro al dev BE del 12/11/2026, al posto del JWT interno). Il BFF passa al backend, con la chiave condivisa, solo il CF dell'operatore **dopo il login** (al login passa anche token e `ipBrowser` per LCCE, INT-09); l'ente è quello dell'endpoint scelto. Per l'operatore non c'è filtro sull'ente; il filtro su `codice_ente` resta solo sulle rotte delle aziende (`/api/v1`), non esposte. ~~Gli `X-APIM-*` in arrivo da fuori si scartano.~~ Gli `X-APIM-*` non si scartano: senza la chiave condivisa la richiesta è rifiutata tutta con 401, prima che vengano letti (team BE, 18/11/2026; vedi Conflict). Snapshot e manutenzione il BFF li chiama su `/internal/v1/backoffice/endpoint/{endpId}/...`, come le altre rotte di CDU-14. Profili di back office: operatore e operatore di configurazione (CSI lo creerà sul Configuratore). In V1.0 nessun limite per azienda: l'operatore lavora su tutte le aziende come oggi.
- **Webapp Cittadino:** SANSOL chiama il backend tramite APISAN in basic authentication. I server di backend non sono visibili dall'esterno. Il contratto resta quello di [[wiki/docs/adr/ADR-025-contratto-cittadino-soap-consensobeservice\|ADR-025]]: SOAP con adeguamenti minimi (revisione chiusa il 16/11/2026).
- **Aziende e laboratori:** SOAP `ConsprefService` con certificati, come oggi: WS-Security X509 con firma del messaggio e timestamp (specifica v02c e codice, verifica del team di sviluppo del 06/11/2026). ~~mutual TLS~~. Le notifiche SRV-03/SRV-04 sono inviate da BATCH-01.
- **Regole di rete:** a carico di CSI.
- 🆕 **Servizi esistenti e servizi nuovi (20/11/2026):** un servizio SOAP esistente che si può riusare resta SOAP (per esempio LCCE `getTokenInformation2`, `ConsensoBeService`, `ConsprefService`); le funzioni nuove chiamate dal BFF sono tutte REST. Il REST `/login/token-information2` del Configuratore è nuovo e a CONSPREF non serve (INT-09).

Casi d'uso coinvolti:

- **CDU-15 e CDU-16:** i servizi restano nel codice e non sono esposti in V1.0.
- **CDU-17 (proposta Exprivia del 06/11/2026, da confermare con CSI, ST-11):** il centro stella resta. In V1.0 l'**operatore di configurazione** (vede tutte le aziende) scarica lo snapshot da CDU-14, in un CSV **identico** a quello dell'allineamento massivo di oggi ([[wiki/sources/2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c\|specifica v02c]], cap. 9). Il sistema blocca le acquisizioni solo durante la generazione e segna l'endpoint COMPLETATO allo scaricamento. L'azienda carica il file come fa oggi. I servizi REST per i SIA (download e conferma) restano nel codice ma **non sono esposti in V1.0**, come CDU-15 e CDU-16 (opzioni A+D). ⛔ 27/11/2026: fuori dal flusso di sviluppo V1.0 ([[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|risposte CSI]]).
  - ~~Il batch del SIA scarica lo snapshot e conferma la fine in mutual TLS, come per `ConsprefService` (decisione dedotta).~~ Superato: `ConsprefService` non usa il mutual TLS (vedi Conflict sotto).
  - **Vincolo: nessun adeguamento da parte delle ASR.** Ogni scenario in cui il SIA chiama un servizio nuovo richiede un client lato ASR, quindi oggi è escluso. Le strade valutate il 06/11/2026 lo richiedono tutte:
    - API Manager solo per CDU-17 e manutenzione (codice già pronto, ma client OAuth2 per ogni ASR);
    - firma WS-Security come `ConsprefService`;
    - mutual TLS (stima del team di sviluppo: 3-5 giorni, più la configurazione di CSI).
    Se un giorno servisse, ci vorrà un nuovo ADR.
  - Alternativa automatica da proporre a CSI, senza lavoro per le ASR: reinviare i consensi attivi al nuovo endpoint con SRV-03 tramite BATCH-01. È però un push massivo, contrario alla scelta del 20/07 ([[wiki/docs/adr/ADR-006-batch-03-pull-cdu-17\|ADR-006]]).
- **Servizi sugli endpoint** (inserimento, modifica, eliminazione): usati solo dalla webapp (CDU-14).
- **Manutenzione di un'azienda** (`IN_MANUTENZIONE`, BE-25): proposta Exprivia del 06/11/2026, da confermare con CSI (ST-11). La imposta e la toglie **solo l'operatore** da CDU-14 (BE-25b), su richiesta dell'azienda. Il servizio REST per l'azienda resta nel codice ma non è esposto in V1.0. ~~L'azienda la dichiara in mutual TLS, sullo stesso canale di CDU-17 (decisione dedotta).~~ ⛔ 27/11/2026: fuori dal flusso di sviluppo V1.0 ([[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|risposte CSI]]).

> ⚠️ **Conflict (06/11/2026):** il [[wiki/sources/2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c\|documento CPROL v02c]] (§2.3 e §10) dice che `ConsprefService` (SRV-01/02) è protetto con **WS-Security X509** (Sign and Encrypt sul messaggio SOAP, un certificato per ogni sistema ASR, associato al sistema nel DB). Il **mutual TLS**, con un solo certificato, lo usa invece CSI per chiamare le ASR (SRV-03/04). Nella [[wiki/sources/2026-10-28-call-csi-analisi-dubbi\|call del 28/10]] CSI ha detto solo «SOAP con certificati». Quindi «mutual TLS come per `ConsprefService`» (aziende, CDU-17, manutenzione) non trova conferma nel documento.
> - **Verifica del team di sviluppo sul codice, legacy e nuovo (06/11/2026):**
>   - `ConsprefService` verifica firma XML e timestamp con un keystore (in produzione `TrustedCAKeyStore.jks`). Non legge nessun certificato client TLS. Il `web.xml` prevede solo BASIC, per `ConsensoBeService`.
>   - **Non esiste un legame tra certificato e azienda**, nemmeno nel legacy: è accettata qualunque firma valida per il keystore. Questo contraddice la specifica §2.3.
>   - Anche le notifiche verso le aziende (SRV-03/04) sono **firmate**, non in mutual TLS come dice la specifica. Nel legacy c'è una configurazione di mutual TLS che il client delle notifiche non usa. Dai sorgenti non si vede se l'infrastruttura imposta un certificato client a livello di JVM.
>   - Nel notificatore legacy, l'alias del certificato di firma di produzione è `cert_test_2024` (nei profili cert/tst `cert_demo20`).
>   - ⚠️ **Sicurezza:** nel nuovo backend i REST di CDU-17 e manutenzione non hanno né certificato né token. Prendono il codice ente dall'header dell'API Manager, che senza API Manager nessuno imposta. Esposti così, chiunque raggiunga la rete potrebbe agire su qualunque ente. Per questo non si espongono in V1.0 (vedi CDU-17 e manutenzione sopra).
>   - 🆕 **Riscontro del team BE (17 e 18/11/2026):** le rotte `/api/v1` per le aziende (CDU-15, CDU-16, CDU-17, CDU-14 per creare, modificare ed eliminare gli endpoint, manutenzione BE-25) sono predisposte per un uso futuro e non esposte in V1.0. Sono protette dalla stessa chiave condivisa del BFF: senza chiave la richiesta è rifiutata tutta con 401, prima che si leggano gli `X-APIM-*`. Con la chiave gli `X-APIM-*` vengono letti come arrivano, e `X-APIM-Codice-Ente` è quello mandato dal chiamante: chi ha la chiave può presentarsi come qualunque ente. In V1.0 la chiave ce l'ha solo il BFF, che chiama solo le `/internal/v1` e non imposta gli `X-APIM-*`, quindi le `/api/v1` restano inutilizzate. **La chiave condivisa non va mai data ai SIA delle aziende.** Prima di aprire le `/api/v1` alle aziende serve un modo affidabile per sapere quale azienda chiama: un API Manager che verifichi l'ente, oppure una credenziale per ogni azienda legata al suo ente con `cons_t_client_ente`, che oggi non esiste. Serve un nuovo ADR, come già previsto nelle Consequences.
> - **Da chiedere a CSI (ST-11):**
>   - il centro stella resta, senza lavoro per le ASR: in V1.0 l'operatore di configurazione scarica lo snapshot nello stesso tracciato CSV dell'allineamento massivo di oggi e l'azienda lo carica come ora. Ci mandate un file di esempio? Confermate questa strada, o preferite il reinvio con SRV-03 tramite BATCH-01?
>   - in produzione `ConsprefService` chiede anche il certificato client TLS, per esempio su un proxy o sul bilanciatore?
>   - nelle notifiche in uscita il certificato client TLS è impostato a livello di JVM o di server?
>   - `cert_test_2024` è il certificato giusto per la produzione?
>   - il legame tra certificato e azienda manca anche nell'AS-IS: è un rischio accettato o va aggiunto?
> ~~Unresolved.~~
> ✅ **Risolto 02/12/2026:** la prima domanda è superata dalle risposte CSI del 27/11 (snapshot fuori V1.0). Domande sui certificati: il nuovo backend replica il vecchio sistema (firma WS-Security in ingresso e sulle notifiche, keystore, nessun legame tra certificato e azienda); certificati, keystore e configurazione TLS di produzione a cura di CSI.

## Consequences

- Le API si progettano «esponibili in futuro», con uno swagger ridotto. L'apertura a fruitori esterni richiede un nuovo ADR, che sceglierà il meccanismo: API Manager, certificati o altro.
- **Non si fanno:**
  - integrazione con APIMBBONE e sottoscrizioni;
  - token OAuth2;
  - header inoltrati dal gateway;
  - la tabella `cons_t_client_ente`.
- L'isolamento per ente resta solo dove un servizio lo richiede (filtro su `codice_ente`).
- Rate limiting e throttling applicativi (bucket4j, resilience4j) non sono richiesti in V1.0: non ci sono fruitori esterni.
- Da allineare: [[wiki/concepts/sicurezza-cdu-15-16\|sicurezza-cdu-15-16]], [[wiki/analyses/analysis-2026-05-06-openapi-cdu-15-16\|analysis-2026-05-06-openapi-cdu-15-16]], [[wiki/concepts/alternativa-batch-03-pull\|alternativa-batch-03-pull]] §3.6, [[wiki/docs/adr/ADR-006-batch-03-pull-cdu-17\|ADR-006]], [[wiki/docs/adr/ADR-024-cdu-14-destinazione-endpoint\|ADR-024]], tracker dei punti aperti (API-06, BE-25, PULL-09, SEC-01÷06) e SRS (§3.2, §6.15-6.17, §7.4, §8.4.11).
