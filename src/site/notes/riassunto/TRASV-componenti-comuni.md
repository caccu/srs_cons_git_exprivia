---
{"dg-publish":true,"permalink":"/riassunto/trasv-componenti-comuni/","dg-note-properties":{}}
---

# Componenti trasversali (riusati da più CDU)

Questi componenti vanno costruiti una volta sola e riusati. Quasi tutti i CDU operativi passano da qui.

Riferimenti: SRS v10 §2.3, §3, §4, §5, §6.4 (algoritmo canonico), §8; ADR-004, 005, 007, 008, 014, 015, 018, 021, 023.

---

## 1. Stack e infrastruttura

| Livello | Scelta |
|---|---|
| Frontend | Angular 21, SPA servita da Apache 2.4; componenti UI QUASAR forniti da CSI (accesso al repository da concordare); accessibilità AgID WCAG 2.1 AA |
| Backend | Spring Boot ≥ 3.4.10, Java 17 (Temurin) |
| DB | PostgreSQL 18 su DBaaS Nivola, istanza per ambiente (oggi DEV e pre-produzione). Su DEV viene ribaltato il DB di TEST PG 9.6 |
| Esecuzione | IaaS Nivola (VM), **non** Kubernetes. Deploy ADA/Chef |
| Toolchain | GitLab CSI → Jenkins CI (SonarQube) → Jenkins CD → Artifactory → ADA → consegna su ASGARD |

Regole pratiche:
- credenziali (JDBC, IRIS/AURA, UNP) **mai nel repository**: variabili d'ambiente iniettate dall'infrastruttura (meccanismo segreti ancora da definire con CSI, INF-05);
- HikariCP dimensionato sul limite di connessioni DBaaS (indicativo: ≤ 40 per istanza con 2 istanze e 100 connessioni totali);
- SpringDoc/Swagger UI attivo solo negli ambienti non produttivi.

## 2. Sicurezza: due mondi distinti

**Webapp Operatore → Backend (diretto, senza API Manager)**
- L'operatore si autentica sul PUA (RUPAR/IRIDE o SPID/CIE/CNS).
- Il backend risolve il profilo con `getTokenInformation2` (AS-IS: `GET /cittadino/token/{token}`) e verifica che l'utente sia operatore (AS-IS: `/cittadino/login` risponde 200 o 403).
- **Due profili** di Back Office sul Configuratore Regionale (call CSI 28/10/2026, corregge il profilo unico del 06/08): operatore di sportello (CDU-06÷11, già censito) e profilo di configurazione (CDU-12÷14, nuovo; nome definito da CSI). CDU-01a comune; l'utente non seleziona il profilo, l'interfaccia mostra le sezioni abilitate. Il backend legge il profilo da LCCE, il BFF riserva CDU-12÷14 al profilo di configurazione (dev, 18/12/2026).
- Il CF dell'operatore si legge **dalla sessione**, mai dal path o dal body.

**SIA/aziende → Backend REST (V1.0: nessun REST esposto ai SIA; CDU-15/16 solo nel codice; CDU-17 e manutenzione fuori V1.0)**
- Nessun API Manager né OAuth2 nel TO-BE V1.0 (ADR-027, approvato da CSI nella call del 05/11/2026).
- CDU-15 e CDU-16: sviluppati nel backend ma non esposti ai SIA.
- CDU-17 (snapshot) e manutenzione: ⛔ fuori dal flusso di sviluppo V1.0 (risposte CSI del 27/11/2026): il pregresso di un nuovo endpoint lo migrano le ASR fuori linea, CSI fa un export se serve. I REST per i SIA restano nel codice, non esposti.
- `EnteAuthorizationFilter` (Spring Security custom): l'azienda opera solo sui propri dati. Le repository applicano sempre `WHERE codice_ente = :authorizedEnte` (difesa in profondità). ⚠️ Oggi il filtro prende il codice ente dall'header dell'API Manager, che senza API Manager nessuno imposta. In V1.0 il filtro vale solo per le rotte delle aziende (`/api/v1`), non esposte. Gli `X-APIM-*` non si scartano: senza la chiave condivisa la richiesta è rifiutata tutta con 401; con la chiave vengono letti come arrivano, quindi la chiave resta solo al BFF (rischio ST-14). Per l'operatore non c'è filtro sull'ente: il BFF passa solo il CF con la chiave condivisa e l'operatore lavora su tutte le aziende.
- Nessun rate limiting applicativo in V1.0.
- Audit strutturato per ogni chiamata: identificativo dell'azienda chiamante, `codice_ente_requested`, `codice_ente_authorized`, `outcome`, `latency_ms`, `trace_id`. CF mai in chiaro.
- Precondizione infrastrutturale: backend raggiungibile solo dal BFF, da APISAN e, per `ConsprefService`, dai sistemi delle aziende (regole di rete a carico di CSI).
- `cons_t_client_ente` **non** si implementa in V1.0.

**Aziende federate (canale AS-IS)**
- Il servizio SOAP in ingresso `/services/ConsprefService` resta **a contratto invariato** (documento CPROL v02c, maggio 2019; l'SRS cita la v03). Namespace: nel documento `http://conspref.csi.it`, nella wiki finora `http://consprefbe.csi.it/`: fa fede il WSDL reale. Va sbloccato nella configurazione di sicurezza del nuovo backend con autenticazione equivalente all'AS-IS: secondo il documento WS-Security X509 Sign and Encrypt con timestamp, un certificato per sistema ASR associato nel DB, certificato vecchio e nuovo accettati insieme durante il rinnovo (verificato sul sorgente dal team di sviluppo il 06/11/2026: firma XML e timestamp con keystore `TrustedCAKeyStore.jks`, ma **nessun legame tra certificato e azienda**, al contrario di quanto dice il documento; conflitto in ADR-027, ST-11).
- Le aziende già federate restano su questo canale. In V1.0 non c'è un REST per le aziende (proposta A+D). ~~Il REST in mutual TLS si affianca.~~

## 3. Ciclo di vita del consenso (logica TO-BE indicata da CSI, 23/11/2026)

Fonte: documento CSI «Passaggi di stato CONSPREF» V01 (wiki `sources/2026-11-23-passaggi-stato-consenso-csi`). Sostituisce il modello precedente a cinque stati (NON_ESPRESSO, ATTIVO, NEGATO, SCADUTO, ANNULLATO). Stato e valore sono separati (`cons_d_stato`, `cons_d_valore_cons`).

- **Stati:** ATT (attivo); SCA (record superato da una variazione, tiene il suo valore); ANN (annullato per cambio di informativa). I codici in `cons_d_stato` sono da definire: nel documento CSI ATT, SCA, ANN; oggi nel DB A, R, S.
- **Valori:** SI, NO, NE (non espresso, solo sui consensi annullati).
- **Mai espresso:** nessun record in `cons_t_consenso`.
- **A video:** ATT/SI «Acconsento», ATT/NO «Nego»; ANN e mai espresso «non espresso».
- Spariscono NEGATO, REVOCATO, lo SCADUTO da riaccettare e il flag `annulla_consensi`.

Passaggi:
- **Mai espresso → ATT/SI o ATT/NO:** CDU-09 (o CDU-03 cittadino).
- **ATT/SI ↔ ATT/NO:** il record precedente passa a SCA con il suo valore, il nuovo record è ATT. CDU-11/05, senza riaccettare l'informativa.
- **ATT → ANN/NE:** BATCH-02, automatico al cambio di informativa, su tutti i consensi ATT dell'informativa; notificato alle aziende con valore NE. I record SCA non cambiano.
- **ANN/NE → ATT/SI o ATT/NO:** nuova espressione con la nuova informativa. Passa da CDU-09 (rilascio) o da CDU-10, che resta separato (27/11). Il record ANN/NE resta ANN/NE e riceve la data di fine, non passa a SCA (decisione Exprivia del 30/11).

Deciso il 27/11/2026 (risposte CSI e decisioni Exprivia, ST-18):
- annullamento sullo stesso record (schema CSI V01, eccezione ad ADR-015): copia del record ATT nello storico, poi UPDATE ad ANN/NE (vedi §4 e BATCH-02);
- valore dopo l'annullamento: NE, come nel documento;
- record R esistenti: migrazione dei dati vecchi a carico di CSI; il primo «no» R/NO (ST-17) è superato dai codici TO-BE;
- annullamento verso le aziende con SRV-04; se accettano NE lo verifica CSI;
- stati sul SOAP `ConsensoBeService`: a carico di CSI;
- resta aperta la notifica UNP al cittadino sull'annullamento.

Deciso il 30/11/2026 (decisioni Exprivia sulle domande del dev BE; logica completa in ADR-028):
- verso le aziende: da sì a no la revoca SRV-04, come nel vecchio sistema; primo no e da no a sì l'acquisizione SRV-03;
- consenso annullato ed espresso di nuovo: il record ANN/NE riceve la data di fine e nasce il nuovo ATT; le query sugli annullati in vigore filtrano anche su data di fine vuota.

## 4. Motore di storicizzazione (algoritmo canonico, SRS §6.4 ALG02, ADR-015)

Un consenso **non si sovrascrive mai**. Ogni modifica, in **un'unica transazione**:

1. `SELECT` del record valido su `cons_t_consenso`: `data_fine IS NULL` per `cf_cittadino` + `sotto_tipo_consenso` + `cod_asr`.
2. `UPDATE` di chiusura: `data_fine = NOW()`, `login_operazione` = CF di chi opera.
3. `INSERT` in `cons_s_consenso` con copia del record chiuso e FK `cons_id`.
4. `INSERT` del nuovo record in `cons_t_consenso`: `tipo_stato`, `valore_consenso`, `d_informativa_id`, `data_acquisizione = NOW()`, `data_fine = NULL`, `fonte_id`, `cf_delegato` (se presente), `endp_id = NULL` (valorizzato solo per consensi arrivati da SIA), `uuid`.
5. `INSERT` in `csi_log_audit` (`operazione`, `ogg_oper = 'cons_t_consenso'`, `key_oper` = id del record).
6. `INSERT` in `cons_t_notifica`, un record per ogni endpoint attivo associato al sotto-tipo in `cons_r_sotto_tipo_cons_asr_endpoint`, con `not_stato = 'DA_INVIARE'`.

Il rilascio di un consenso nuovo (CDU-09) fa solo i passi 4, 5, 6. Con la logica CSI il record chiuso al passo 2 prende lo stato SCA e tiene il suo valore (come la S chiusa di oggi). Un record ANN chiuso da una nuova espressione resta invece ANN/NE (30/11). BATCH-02 invece non chiude il record: copia il record ATT nello storico e aggiorna lo stesso record ad ANN/NE (schema CSI, 27/11; eccezione ad ADR-015).

Coerenza obbligatoria (§8.4.10): `cons_t_consenso.sotto_tipo_consenso` (NOT NULL) deve coincidere con `cons_d_informativa.sotto_tipo_consenso` dell'informativa referenziata. Va garantita nel codice.

**Consenso regionale**: il valore si salva N volte, una per ogni ASR collegata al consenso, tutte con lo stesso valore. Il legame consenso-azienda è salvato a parte, anche per le aziende senza endpoint (modifica al DB da segnalare a CSI, 14/12/2026). Un'azienda che perde tutti gli endpoint resta collegata: riceve i record, ma nessuna notifica. Senza aziende collegate il salvataggio è rifiutato con errore (BE-05). Un'azienda collegata dopo l'espressione non ha record (mai espresso); alla prima variazione o revoca il salvataggio scrive il record anche per lei, come prima espressione notificata con SRV-03 (04/12/2026). Vale per tutti i canali: operatore, cittadino e sistemi aziendali (03/12/2026); contratti SOAP invariati, il cittadino vede un solo consenso regionale. I consensi regionali AS-IS migrati in un solo record sull'ASR 999 li adegua CSI al nuovo modello (DEV-07, 02/12/2026); la 999 resta come ente regionale «Regione Piemonte». **Consenso aziendale**: un record per coppia consenso/azienda, ogni azienda con la propria informativa.

## 5. Campi di tracciatura valorizzati dal backend

Il frontend non li invia mai:

| Campo | Operatore (CDU-09/10/11) | Cittadino (BE iso) | Batch |
|---|---|---|---|
| `fonte_id` | fonte Punto Assistito censita in `cons_d_fonte` (`PASS` etichetta logica; `WA_PASS`, già usato (BE-01 chiuso il 24/11); nel contratto SOAP, documento CPROL v02c: `PASS` / `WA_PASS`) | fonte cittadino AS-IS (`CITT`) | invariato dal record originale |
| `login_operazione` | CF operatore da sessione PUA | CF cittadino | `BATCH-02` / `BATCH_SCADENZA_INF` |
| `ruoloop_id` | vuoto, come nel vecchio sistema che non lo ha mai scritto (decisione 24/11/2026; l'SRS chiede i dati dell'operatore, da correggere) | NULL | — |
| `cf_delegato` | NULL | CF del delegato se in sessione di delega (ricevuto in input) | copiato |

## 6. Audit e tracciatura

- **`csi_log_audit`**: ogni evento di business (timestamp, utente, profilo, CF assistito, operazione, esito, IP, dettagli/errore, payload).
- **`cons_t_traccia_serv_est`** (tabella nuova, obbligatoria): ogni chiamata in uscita verso AURA, UNP, SIA, con request/response completi, esito, codice/descrizione errore e FK `audit_id`.
- Date di audit e tracciature in ora italiana, come nel vecchio sistema (dev BE, 24/11/2026).
- Su una richiesta rifiutata (dalle aziende via SOAP o dal back office) l'audit della chiamata e la traccia della verifica su AURA restano salvati, come nel vecchio sistema (dev BE, 24/11/2026).
- Conservazione di audit e tracce: in V1.0 nessuna pulizia, come nel vecchio sistema. Il periodo, indicativamente sei mesi secondo la linea guida CSI sui log, lo concorda CSI con il cliente; quando sarà fissato, si aggiungerà la pulizia a carico dell'applicazione (15/12/2026).
- Log applicativo SLF4J/Logback; dati personali mascherati. La raccolta centralizzata dei log sull'IaaS è un'attività CSI, come l'infrastruttura (INF-05).

## 7. Integrazioni esterne

| Sistema | Protocollo | Usato da | Note |
|---|---|---|---|
| AURA | SOAP, WS-Security UsernameToken (PasswordText) con credenziali IRIS | CDU-07 | Servizio `FindProfiliAnagrafici` (`getProfiloSanitario` non usato, come nel vecchio back office; 24/11/2026); nessun servizio nuovo: WSDL e credenziali IRIS DEV sono già nei properties (INT-01). Chiamata solo da `rconsprefbe`. Nessuna chiamata a SistemaTS (ADR-009) |
| SIA ASR (uscita) | SOAP, WSDL AS-IS v03 invariato | BATCH-01 | SRV-03 NotificaAcquisizioneConsenso, SRV-04 NotificaRevocaConsenso (confermati, BAT-01); da sì a no SRV-04, primo no e da no a sì SRV-03 (30/11); l'annullamento va alle aziende con SRV-04 e valore NE (27/11); se le aziende accettano NE lo verifica CSI |
| SIA ASR (ingresso) | SOAP `/services/ConsprefService` | aziende federate, LIS | contratto invariato (DEV-03); LIS verificato su TEST, conferma produzione a CSI (INT-07) |
| Webapp Cittadino (ingresso) | SOAP `ConsensoBeService` via APISAN | SANSOL | WSDL AS-IS, 10 operazioni, a contratto invariato (ADR-025) |
| PUA / LCCE (Configuratore) | `getTokenInformation2` (`TokenInformationService`), SOAP del legacy riusato (il REST `/login/token-information2` è nuovo e non serve); autenticazione del SOAP da confermare (INT-09: il PDF indica la basic auth solo per il REST) | CDU-01a, dal backend (come AURA) | token monouso; `applicazione` = CONSPREF, `ipBrowser` = IP del browser passato dal BFF (altrimenti `AUTH_ER_602`); SUCCESSO = abilitato; profilo in `funzionalitaAbilitate` (ST-16); CF da header IRIDE, da confrontare **sempre** con quello restituito (SOLCONFIG SDI-01 V07); indirizzi e credenziali da CSI (INT-09) |
| SIA ASR (ingresso REST) | nessuno in V1.0 | CDU-15/16: nel codice, non esposti (servirebbe sviluppo da parte delle ASR); CDU-17 e manutenzione fuori V1.0 (27/11) | ~~OpenAPI dei servizi degli endpoint a cura di Exprivia (PULL-09)~~ non serve più (02/12/2026) |
| Notificatore UNP (`notify-mb`) | REST | BATCH-02 | in V1.0 solo la notifica di annullamento al cittadino; resta aperta (ST-18); canale scelto da UNP in base alle preferenze del cittadino |
| Notificatore di Deleghe | REST | conferma rilascio al cittadino dopo `COMPLETATO`, un avviso per record, uno solo per i record pronti nello stesso giro (~~cittadino/delegato~~, 15/12/2026) | è `notify-mb`, la stessa API dell'UNP (INT-10 chiuso il 20/11/2026); ADR-012 resta valido per il momento dell'invio |
| Gestione Deleghe | — | nessuno | fuori perimetro |

Client SOAP: **Apache CXF** (`cxf-spring-boot-starter-jaxws`), Spring-WS solo come fallback (ADR-014).

## 8. Errori

- Formato **RFC 7807** (`application/problem+json`) per tutti i 4xx/5xx REST (ADR-018).
- Deciso 03/12/2026 (DEV-04, dopo la risposta CSI): stessi casi di errore su tutti i canali, perché la logica di business è la stessa. Sui REST 502 sistema esterno irraggiungibile, 409 vincolo DB violato, 503 DB non disponibile; sui servizi SOAP (Webapp Cittadino, aziende) gli stessi casi con il formato di errore di oggi.

## 9. Form Renderer dinamico (ADR-008, ADR-023, risposta FE 01/10/2026)

Usato da CDU-09, CDU-10, CDU-11. La **struttura** del form è fissa, i **contenuti** vengono dal DB:

| Elemento | Fonte DB | Configurato in |
|---|---|---|
| Descrizione consenso | `cons_d_sotto_tipo_cons.desc_sotto_tipo_cons` | CDU-12 |
| Valori ammessi del radio (`valori_ammessi`) | `cons_r_consenso_valore` + `cons_d_valore_cons.desc_consenso` | CDU-12 (migrazione: SI/NO per tutti i sotto-tipi esistenti) |
| Descrizione estesa, Domanda, Testo aggiuntivo | `cons_r_consenso_parametro` (chiavi in `cons_d_parametro`) | CDU-12 |
| Flag `online` | `cons_d_informativa` | CDU-13 |
| Informativa (per azienda se aziendale) | `cons_d_informativa` + `cons_r_informativa_asr` | CDU-13 |

Ordine fisso dei blocchi: intestazione (consenso e azienda) → informativa (PDF) → descrizione estesa → domanda con radio → testo aggiuntivo → checkbox presa visione → Salva.

Le regole di visibilità dipendono da operazione e stato e le **calcola il backend** (campo `regole` nella risposta). Il FE non le ricalcola:

| Operazione | Stato | Valore precedente | Valore modificabile | Checkbox informativa |
|---|---|---|---|---|
| RILASCIO (09) | mai espresso / ANN | — | sì, obbligatorio | obbligatoria |
| MODIFICA (10) | ANN (CDU-10 resta separato, 27/11) | nascosto | sì, obbligatorio | obbligatoria |
| CAMBIO_VALORE (11) | ATT (SI o NO) | precompilato | sì | no, informativa in sola lettura |

Contratto proposto (deciso tra team FE e BE, autorizzazione CSI DEV-01):

```
GET  /consensi/{cfAssistito}/form?sotto_tipo_consenso_id=..&cod_asr=..&operazione=RILASCIO|MODIFICA|CAMBIO_VALORE
POST /consensi/{cfAssistito}          (CDU-09)
PUT  /consensi/{cfAssistito}          (CDU-10)
PUT  /consensi/{cfAssistito}/valore   (CDU-11, già deciso in ADR-023)
```

La GET restituisce: `sotto_tipo_consenso_id`, `codice`, `descrizione`, `tipo_consenso`, `cod_asr`/`desc_asr`, `parametri{descrizione_estesa, domanda, testo_aggiuntivo}`, `valori_ammessi[]`, `stato_corrente`, `valore_corrente`, `informativa{d_informativa_id, descrizione, data_decorrenza, pdf_url}`, `regole{mostra_valore_precedente, valore_modificabile, accettazione_informativa_richiesta, informativa_sola_lettura, bloccato_allineamento}`.

Corpo dei salvataggi: `{sotto_tipo_consenso_id, cod_asr, valore_consenso, d_informativa_id, accettazione_informativa}`. Gli ultimi due sono assenti per CDU-11.

## 10. Modello dati: cosa cambia rispetto all'AS-IS

Tabelle e colonne che **non esistono nel DB AS-IS** e vanno create con gli script di migrazione TO-BE:

| Oggetto | Serve a |
|---|---|
| `cons_d_informativa.online` (boolean); `.annulla_consensi` non serve più con la logica CSI (annullamento automatico) | CDU-09/13 (deroga V03 approvata da CSI, GOV-02) |
| `cons_d_informativa.stato_elaborazione` (DA_ELABORARE / IN_ELABORAZIONE / ELABORATA) | BATCH-02 |
| `cons_d_asr.tipo_ente` (NAZIONALE / REGIONALE / AZIENDALE) | CDU-12, CDU-14 |
| `cons_r_asr_endpoint.stato_allineamento` (DA_ALLINEARE / IN_CORSO / COMPLETATO / ERRORE) | CDU-09, CDU-14, CDU-17 (fuori V1.0 dal 27/11) |
| `cons_t_notifica`: `flag_notifica_cittadino`, `num_tentativi`, `notificatore_uuid`, `notificatore_data_invio` | BATCH-01/02 |
| `cons_t_consenso` / `cons_s_consenso`: `sotto_tipo_consenso` NOT NULL, `endp_id` | tutti gli algoritmi |
| `cons_r_consenso_valore` (popolata SI/NO) | Form Renderer, CDU-12 |
| `cons_r_consenso_parametro`, `cons_d_parametro` | Form Renderer, CDU-12 |
| `cons_t_traccia_serv_est`, `cons_t_batch_errori`, `cons_d_asr_destinazione`, `cons_t_allegato`, `cons_d_allegato_tipo`, `cons_r_sotto_tipo_cons_asr_endpoint`, `cons_r_asr_endpoint` | vari CDU |
| rinomina `cons_d_valore_consenso` → `cons_d_valore_cons` | mapping nel piano di migrazione |

Indici su tutte le FK e su `cf_cittadino`. La redazione del piano di migrazione (CONSPREF-DMP) è in carico a CSI.
