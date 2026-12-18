---
{"dg-publish":true,"permalink":"/wiki/concepts/batch-processes/","title":"Processi Batch — BATCH-01, BATCH-02, BATCH-03","tags":["batch","notifica","scadenza","allineamento","soap","asincrono","rischio","mf64","mf66","mf33","skip-locked"],"dg-note-properties":{"title":"Processi Batch — BATCH-01, BATCH-02, BATCH-03","aliases":["Processi Batch — BATCH-01, BATCH-02, BATCH-03"],"type":"concept","tags":["batch","notifica","scadenza","allineamento","soap","asincrono","rischio","mf64","mf66","mf33","skip-locked"],"created":"2026-05-05","updated":"2026-12-18","sources":["2026-03-02-conspref-srs-v1-revised","2019-06-01-webservice-consenso-regionale-v03","2019-03-20-acc-del-cdu-01-servizi-acquisizione","2026-10-21-riscontro-dev-deployment-to-be","2026-11-23-passaggi-stato-consenso-csi","2026-11-23-risposte-csi-domande-funzionali","2026-11-27-risposte-csi-riscontro-stati-cdu17","2026-11-30-risposte-dev-be-stati-endpoint"],"related":["[[wiki/concepts/ciclo-vita-consenso\|Ciclo di Vita del Consenso]]","[[Gestione Consensi - Applicativo]]","[[wiki/sources/2019-06-01-webservice-consenso-regionale-v03\|Specifica WebService ConsensoRegionaleAziendale v03 (AS-IS)]]","[[Sistemi Esterni Integrati]]","[[valutazione-qualita-srs-consensi|Valutazione Qualità SRS — Gestione Consensi]]","[[wiki/concepts/alternativa-batch-03-pull\|Alternativa BATCH-03 — PULL CDU-17 (centro stella)]]","[[analysis-2026-05-14-risposte-mf-srs-v3]]","[[ADR-028-macchina-stati-csi|ADR-028 — Macchina a stati TO-BE (logica CSI V01)]]"]}}
---


# Processi Batch

Processi asincroni del sistema TO-BE [[wiki/concepts/gestione-consensi-applicativo\|Gestione Consensi - Applicativo]]. Assenti nell'AS-IS — introdotti per disaccoppiare la logica di notifica/scadenza/allineamento dall'acquisizione sincrona.

> **Aggiornamento revisione SRS v3 (2026-05-14):**
> - BATCH-01: scheduling **5 minuti** con `SELECT FOR UPDATE SKIP LOCKED` (MF64R63) — sostituisce AS-IS 30 minuti
> - BATCH-02: SQL canonico per nuova informativa (MF66R65)
> - BATCH-03 push: **rimosso** — sostituito da PULL CDU-17 (MF69R68, ex TR34/TR68). Vedi [[wiki/concepts/alternativa-batch-03-pull\|Alternativa BATCH-03 — PULL CDU-17 (centro stella)]]
> - Notifica cittadino: via **Notificatore di Deleghe** (NON UNP), parte solo post-COMPLETATO (MF33R31)

---

## BATCH-01 — Notifica acquisizione consensi

**Trigger:** Ogni CDU che modifica un consenso inserisce record in `cons_t_notifica`
**Frequenza:** **Ogni 5 minuti** (MF64R63 — sostituisce AS-IS 30 min)
**Concorrenza:** `SELECT FOR UPDATE SKIP LOCKED` su `cons_t_notifica` per prevenire sovrapposizioni fra esecuzioni successive (MF64R63)
**Azione:** Chiama WebService SOAP verso ogni ASR coinvolta per notificare acquisizione/modifica consenso
**Contratto WSDL:** [[wiki/sources/2019-06-01-webservice-consenso-regionale-v03\|Specifica WebService ConsensoRegionaleAziendale v03 (AS-IS)]] — invariato nel TO-BE (confermato da [[wiki/entities/csi-piemonte\|CSI Piemonte]])

### Pattern di lock concorrenza (MF64R63)

```sql
-- Lettura batch di notifiche da inviare, con lock skip-locked per parallelismo sicuro
SELECT n.not_id, n.cf_cittadino, n.codice_consenso, n.endp_url, ...
FROM cons_t_notifica n
WHERE n.not_stato = 'DA_INVIARE'
  AND n.data_cancellazione IS NULL
ORDER BY n.data_creazione
LIMIT :batch_size
FOR UPDATE SKIP LOCKED;
```

Conseguenze:
- Più istanze (backend) di BATCH-01 possono girare in parallelo senza collisioni
- Notifiche non duplicate
- Notifiche in stato di lock da una run non sono prese da run successive — evitando sovrapposizione AS-IS che aveva motivato il 30 min

### Payload notifica

| Campo payload | Fonte |
|---|---|
| `codFiscale` | Consenso espresso |
| `codAsr` | Endpoint destinatario |
| `codConsenso`, `valConsenso` | Consenso espresso |
| `dataAcquisizione` | Timestamp acquisizione |
| `codOperatore`, `fonte` | Tracciatura origine CDU |

### Selezione endpoint (MF24R23)

Vedi 6.14 CDU-14 (Gestione ente ed endpoint) e ALG01 (Selezione nuovi endpoint) per la logica di selezione degli endpoint in base alla configurazione dell'ente.

### Tabella transizioni stato `cons_t_notifica` (MF64R63 — da aggiungere SRS)

| Da | A | Trigger |
|---|---|---|
| (creazione record) | `DA_INVIARE` | INSERT da CDU che acquisisce/modifica consenso |
| `DA_INVIARE` | `IN_INVIO` | BATCH-01 lock + invio in corso |
| `IN_INVIO` | `INVIATO` | Response 2xx da SIA |
| `IN_INVIO` | `ERRORE` | Response 4xx/5xx o timeout |
| `ERRORE` | `IN_INVIO` | Retry da BATCH-01 al giro successivo (ogni 5 minuti, senza backoff; EXP-06) |
| `ERRORE` | `ERRORE_PERMANENTE` | Dopo 3 tentativi falliti (SRS §7.1 ALG02 / §8.4.2) → `cons_t_notifica_errore_dett` |

### Gestione errori

Decisioni Exprivia del 30/10 e del 02/12/2026, confermate da CSI il 03/12/2026 (EXP-06, [[wiki/docs/adr/ADR-007-batch-01-5min-skip-locked\|ADR-007]], [[wiki/sources/2026-12-03-risposte-csi-domande-henri\|2026-12-03-risposte-csi-domande-henri]]):
- 3 tentativi (`MAX_TENTATIVI` configurabile), uno per giro del batch, senza backoff; poi `ERRORE_PERMANENTE`, con il dettaglio in `cons_t_notifica_errore_dett`.
- Un'azienda che non risponde (connessione o timeout) si salta fino al giro dopo, senza consumare tentativi.
- A ogni giro, prima degli invii, una chiamata di verifica SRV-05 per endpoint, come il vecchio batch. Se non riesce, in quel giro nessun invio a quell'endpoint e mail ai suoi contatti (04/12/2026).
- Invio in ordine verso ogni endpoint: al primo invio non riuscito, di qualunque tipo, il batch si ferma su quell'endpoint e al giro dopo riparte dalla stessa notifica, come il vecchio batch (03/12/2026).
- Dopo l'errore permanente le notifiche successive verso quell'endpoint ripartono. La notifica in errore permanente si riprende a mano solo se non è stata superata da una più recente verso lo stesso endpoint, per lo stesso cittadino, sottotipo e azienda (03/12/2026).
- Mail di errore come nel vecchio batch, ai contatti dell'endpoint (`cons_t_endpoint_contatto`, ST-19), anche per le revoche non consegnate (BE-27, 03/12/2026). Sviluppato (18/12/2026). La mail va alle aziende, non a CSI, salvo indirizzi CSI tra i contatti; con l'endpoint fermo riparte a ogni giro (ogni 5 minuti). Per acquisizioni e revoche parte quando la chiamata fallisce, non se l'azienda risponde con esito negativo, come nel vecchio sistema (dev, 18/12/2026). Avvisi ai cittadini non partiti: un codice fiscale già segnalato nelle ultime 24 ore non torna nella mail; se non resta nessun codice la mail non parte; l'avviso si ritenta comunque.
- In TEST il batch gira con un servizio finto che registra gli invii nel log (BE-28).

### Notifica al cittadino post-COMPLETATO (MF33R31)

> Notifica al cittadino (solo al cittadino, 15/12/2026) via **Notificatore di Deleghe** parte **SOLO dopo conferma notifica alle aziende** (stato = COMPLETATO).

Implicazione: dipendenza temporale stretta. Quando tutti i record `cons_t_notifica` per un record di consenso (un avviso per record; uno solo per i record dello stesso cittadino pronti nello stesso giro, 15/12/2026) raggiungono `INVIATO`/`COMPLETATO`, viene innescata la notifica al cittadino. Se BATCH-01 ritarda o fallisce, anche la notifica al cittadino è ritardata.

Distinzione canale:
> 🆕 20/11/2026 (INT-10): sono lo stesso servizio, `notify-mb`; cambia solo l'uso.

- **Notificatore di Deleghe**: conferma post-acquisizione al cittadino (questo caso)
- **Notificatore UNP**: in V1.0 solo la notifica ANNULLATO di BATCH-02, senza chiamata separata di verifica preferenze; nessuna «notifica generica» prevista ([[wiki/sources/2026-10-22-domande-dev-be-unp-cdu-02-08\|BE-09/BE-10, 22/10/2026]]; vedi [[wiki/concepts/sistemi-esterni-integrati\|Sistemi Esterni Integrati]])

### ⚠️ RISCHIO CRITICO — Ambiguità operazione WSDL

> **Problema:** SRS §7.1 nomina "operazione Acquisizione" per BATCH-01. Nella [[wiki/sources/2019-06-01-webservice-consenso-regionale-v03\|Specifica WebService ConsensoRegionaleAziendale v03 (AS-IS)]], i servizi **uscenti** dal Regionale verso le ASR sono **SRV-03 NotificaAcquisizioneConsenso** — non SRV-01 AcquisizioneConsenso (che è inbound ASR→Regionale).
>
> Implementare BATCH-01 chiamando SRV-01 invece di SRV-03 = contratto WSDL sbagliato = errore grave di integrazione.
>
> Per le notifiche di **revoca/annullamento** l'operazione corretta è **SRV-04 NotificaRevocaConsenso** (anch'essa in uscita). L'SRS §7.1 recepisce SRV-03/SRV-04 come nota.
>
> ✅ **Confermato (call CSI 20/07/2026):** SRV-03/SRV-04 sono le operazioni esistenti, **"solo da svecchiare e integrare la nuova logica"**. Non ci sono nuovi servizi. **Resta solo** il dettaglio dei nomi esatti dei campi del tracciato, da recepire in implementazione.
>
> 🆕 **30/11/2026 ([[wiki/sources/2026-11-30-risposte-dev-be-stati-endpoint\|risposte al dev BE]], decisione Exprivia):** verso le aziende il passaggio sì → no si notifica con SRV-04 (revoca, come nel vecchio sistema); il primo no e il passaggio no → sì con SRV-03. Anche l'annullamento si notifica con SRV-04 (27/11/2026).

---

## BATCH-02 — Scadenza informative

**Trigger:** Schedulato — **giornaliero notturno (SRS §7.2)**. ✅ **Call CSI 20/07/2026:** la cadenza esatta è **non vincolante**, da concordare in seguito (ipotesi confermata: una volta al giorno, notturno).
**Azione:** Quando un'informativa scade, aggiorna i consensi collegati in base al parametro `annulla_consensi`:

| `annulla_consensi` | Nuovo stato | Notifica ASR? |
|---|---|---|
| NO | SCADUTO | No |
| SI | ANNULLATO | Sì → INSERT `cons_t_notifica` → BATCH-01 |

> **Notifica al cittadino su ANNULLATO (SRS §7.2):** inviata **direttamente da BATCH-02** tramite **Notificatore Regionale (UNP)** con `flag_notifica_cittadino = TRUE` (distinta dalla conferma di rilascio, che va via Notificatore di Deleghe). Lo stato SCADUTO non genera notifica. ✅ 02/12/2026: confermato, lo prevede il requisito CSI V03 (ST-18 chiuso).

Vedi [[wiki/concepts/ciclo-vita-consenso\|Ciclo di Vita del Consenso]] per semantica completa degli stati.

> 🆕 **Logica TO-BE indicata da CSI il 23/11/2026 ([[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|Passaggi di stato V01]]); ST-18 chiuso il 27/11/2026 (avviso UNP al cittadino confermato il 02/12/2026):** al cambio di informativa un processo automatico (batch) porta sempre tutti i consensi ATT di tutti gli assistiti in ANN con valore NE; la variazione si notifica alle aziende con valore NE. Niente flag `annulla_consensi` e niente SCADUTO per scadenza dell'informativa.
>
> ⚠️ **Conflict:** tabella sopra e ALG02 (SCADUTO o ANNULLATO secondo `annulla_consensi`, nuovo record ancorato all'informativa scaduta); [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]] (solo ANN/NE, sullo stesso record, senza flag). Vale la logica CSI: ALG02 e SRS da adeguare; ~~la scrittura sullo stesso record è da chiarire in ST-18~~. ✅ **Risolto 27/11/2026** ([[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|risposte CSI]]): annullamento sullo stesso record, eccezione ad [[wiki/docs/adr/ADR-015-storicizzazione-immutabile\|ADR-015]]. BATCH-02 copia il record ATT in `cons_s_consenso` e aggiorna lo stesso record ad ANN/NE (`data_fine` NULL, informativa scaduta), scelta utente del 27/11.
>
> ⚠️ **Conflict:** regola già in DEV «ANNULLATO notificato alle aziende come NO» (SRS rev. 1.28); la [[wiki/sources/2026-11-23-risposte-csi-domande-funzionali\|risposta CSI 2.1]] la respinge e la logica CSI notifica NE, mentre oggi SRV-03 ammette solo SI/NO. Vale la logica CSI; ~~da chiarire in ST-18 se le ASR accettano NE~~. ✅ **Risolto 27/11/2026:** l'annullamento si notifica alle aziende con SRV-04 (decisione Exprivia); l'accettazione di NE da parte delle aziende è a carico di CSI.

### SQL canonico — determinazione nuova informativa (MF66R65)

> ℹ️ **Nota (SC67 risolto).** Con la storicizzazione ancorata all'informativa scaduta (vedi ALG02), questa determinazione **non è più necessaria a BATCH-02**: serve al percorso di **ri-accettazione del cittadino** (CDU-04), che individua la nuova informativa corrente quando l'utente ri-esprime il consenso. Conservata qui come SQL canonico di riferimento.

Determinazione della **nuova informativa corrente** (quella ancora valida) per il medesimo `sotto_tipo_consenso`:

```sql
SELECT d_informativa_id AS nuova_d_informativa_id
FROM cons_d_informativa
WHERE sotto_tipo_consenso = :sotto_tipo_consenso_scaduta
  AND (data_scadenza IS NULL OR data_scadenza > NOW())
  AND data_decorrenza <= NOW()
  AND data_cancellazione IS NULL
ORDER BY data_decorrenza DESC
LIMIT 1;
```

Quindi seleziona tutti i consensi collegati all'informativa scaduta in stato `ATTIVO` o `NEGATO`:

```sql
SELECT cons_id, tipo_stato
FROM cons_t_consenso
WHERE d_informativa_id = :id_informativa_scaduta
  AND tipo_stato IN ('ATTIVO', 'NEGATO');
```

### ALG02 — Aggiornamento storicizzato (SC67 risolto per via tecnica)

> ✅ **RISOLTO per via tecnica — SC67 (2026-07-23).** La divergenza §6.13 vs §7.2 si scioglie **ancorando la storicizzazione all'informativa che scade**, senza interpellare CSI (funzionamento lineare, nessun impatto a valle — vedi sotto). Non è una scelta arbitraria: allinea l'SQL §7.2 alla **prosa autoritativa §6.13**.
>
> **Regola.** Alla scadenza dell'informativa **A**, per ogni consenso `ATTIVO`/`NEGATO` collegato ad A, BATCH-02:
> - legge il flag `annulla_consensi` **dall'informativa scaduta A** (sorgente autoritativa = `cons_d_informativa` dell'informativa in scadenza) → nuovo stato `SCADUTO` (flag NO) o `ANNULLATO` (flag SI);
> - **àncora il record terminale alla stessa informativa A** (`d_informativa_id = :id_informativa_scaduta`), non a una nuova informativa.
>
> **Motivazione.** `annulla_consensi` descrive *cosa accade ai consensi alla scadenza di quella informativa* → è una proprietà dell'informativa **A** che scade. La determinazione della "nuova informativa corrente B" **non serve** a BATCH-02: B rileva solo quando il cittadino ri-esprime il consenso (CDU-04, accettazione nuova informativa), non alla scadenza.
>
> **Nessun impatto verificato:**
> - **CDU-17 snapshot** esporta **solo consensi attivi** (SRS §6.17); i record terminali `SCADUTO`/`ANNULLATO` non vi compaiono → l'informativa cui sono agganciati è invisibile al SIA. ⛔ 27/11/2026: fuori dal flusso di sviluppo V1.0 ([[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|risposte CSI]]).
> - Notifica ASR su `ANNULLATO` (BATCH-01/SRV-04) invariata: guidata da `A.annulla_consensi = SI`.
> - `SCADUTO` async (BAT-03) invariato.
>
> ⚠️ **Conseguenza semantica (nota, non blocco).** Nello scenario misto `A(NO) → B(SI)` la regola produce **SCADUTO + no-notifica** (letto da A), non `ANNULLATO`. È l'esito coerente con §6.13. Da segnalare a CSI come *scelta di design*, non come domanda aperta.
>
> **Allineamento SRS:** SQL §7.2 corretto (2026-07-23) su `.md` e `.docx` — JOIN su `c.d_informativa_id`, flag e `d_informativa_id` letti dall'informativa scaduta, riga STATO VARIAZIONI 1.4. Vedi [[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|tracker]].

Per ogni `cons_id` individuato:

**1. Chiudere il record corrente:**

```sql
UPDATE cons_t_consenso
SET data_fine = NOW(), data_modifica = NOW(), login_operazione = 'BATCH_SCADENZA_INF'
WHERE cons_id = :cons_id_da_chiudere AND data_fine IS NULL;
```

**2. Storicizzare il record chiuso** (stessa transazione, ADR-016): `INSERT INTO cons_s_consenso (...) SELECT ... FROM cons_t_consenso WHERE cons_id = :cons_id_da_chiudere`, con FK `cons_id` (SRS §7.2 ALG02, rev. 1.18).

**3. Inserire il nuovo record storicizzato** (stato `SCADUTO`/`ANNULLATO`, ancorato all'informativa scaduta A):

```sql
INSERT INTO cons_t_consenso (
  cf_cittadino, id_aura, nome, cognome, sotto_tipo_consenso, cod_asr,
  d_informativa_id,        -- informativa scaduta A (invariata) — SC67 risolto
  operatore_id, fonte_id, audit_id, tipo_stato, valore_consenso,
  data_acquisizione, data_fine, login_operazione, uuid, cf_delegato,
  endp_id, data_creazione, data_modifica, data_cancellazione
)
SELECT
  c.cf_cittadino, c.id_aura, c.nome, c.cognome,
  c.sotto_tipo_consenso,   -- copiato dal record originale (stessa FK)
  c.cod_asr,
  i.d_informativa_id,      -- informativa scaduta A (i = informativa in scadenza, join su c.d_informativa_id)
  c.operatore_id, c.fonte_id, c.audit_id,
  CASE WHEN i.annulla_consensi = TRUE   -- flag letto dall'informativa scaduta A (SC67 risolto)
       THEN 'ANNULLATO' ELSE 'SCADUTO' END AS tipo_stato,
  c.valore_consenso,
  NOW()  AS data_acquisizione,
  NULL   AS data_fine,
  'BATCH_SCADENZA_INF' AS login_operazione,   -- valore unico per BATCH-02 (allineamento 22/10/2026)
  gen_random_uuid() AS uuid,
  c.cf_delegato,
  NULL   AS endp_id,       -- NULL: valorizzato solo per consensi ricevuti da SIA
  NOW(), NOW(), NULL
FROM cons_t_consenso c
JOIN cons_d_informativa i ON i.d_informativa_id = c.d_informativa_id   -- A: informativa scaduta cui il consenso è collegato (SC67 risolto)
WHERE c.cons_id = :cons_id_da_chiudere;
```

**4. Solo per ANNULLATO:** accodare `cons_t_notifica` (`DA_INVIARE`) per ogni endpoint attivo del sotto-tipo (invio ASR via BATCH-01) e notifica UNP al cittadino. `SCADUTO` non accoda notifiche.

Note tecniche (SRS §BATCH-02):
- `sotto_tipo_consenso` copiato direttamente dal record originale
- `d_informativa_id` → **informativa scaduta A** (invariata), non una nuova (SC67 risolto)
- `annulla_consensi` letto da `cons_d_informativa` dell'**informativa scaduta A**
- `endp_id = NULL` — consensi inseriti/aggiornati da batch non hanno endpoint origine
- `gen_random_uuid()` (PostgreSQL 18 nativa, disponibile da PG13+) per UUID nuovo record

### ⚠️ Differenza semantica AS-IS vs TO-BE — stato SCADUTO

> **AS-IS:** stato SCADUTO impostato durante l'operazione di acquisizione stessa, se il consenso è già presente ([[wiki/sources/2019-03-20-acc-del-cdu-01-servizi-acquisizione\|ACC-DEL-CDU-01 Servizi Acquisizione Consensi (AS-IS)]]).
>
> **TO-BE:** SCADUTO gestito **esclusivamente** da BATCH-02 alla scadenza dell'informativa.
>
> Paradigmi diversi. Se i [[wiki/concepts/sistemi-esterni-integrati\|Sistemi Esterni Integrati]] SIA ASR si aspettano comportamento AS-IS (scadenza sincrona durante acquisizione), il TO-BE potrebbe rompere l'integrazione.
>
> **Azione:** Documentare la differenza nella specifica OpenAPI CDU-15/16 e verificare con tutti i SIA coinvolti.
>
> 🟠 **Stato (call CSI 20/07/2026 — BAT-03):** CSI considera lo Stato SCADUTO un **componente da gestire** e ha rinviato a una **call dedicata** per definirne la gestione asincrona e la comunicazione alle ASR. Punto **ancora aperto**.
>
> 🆕 **23/11/2026:** risposta scritta CSI su BAT-03: invio alle ASR in perimetro. Nella [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|logica CSI V01]] SCA torna a essere solo il record superato, come nell'AS-IS, e lo SCADUTO di BATCH-02 sparisce. ~~Da decidere in ST-18.~~ ✅ ST-18 chiuso il 27/11/2026: BATCH-02 porta i consensi ATT in ANN/NE sullo stesso record ([[wiki/docs/adr/ADR-028-macchina-stati-csi\|ADR-028]]).

---

## Esecuzione su più nodi (riscontro dev BE, 21/10/2026)

`rconsprefbe` gira su due nodi e i batch girano dentro `rconsprefbe` ([[wiki/sources/2026-10-21-riscontro-dev-deployment-to-be\|Riscontro dev]]). I job schedulati sono solo due, BATCH-01 e BATCH-02. Girano su **entrambi i nodi** e si coordinano sul DB con blocchi di riga (`SELECT … FOR UPDATE SKIP LOCKED`, [[wiki/docs/adr/ADR-007-batch-01-5min-skip-locked\|ADR-007]]). Niente ShedLock né advisory lock, nessuna configurazione per nodo.

| Job | Coordinamento |
|---|---|
| BATCH-01 | Ogni notifica `cons_t_notifica` è presa da un solo nodo; una transazione per notifica |
| BATCH-02 | Un nodo prende le informative scadute e le marca `IN_ELABORAZIONE` in una transazione breve; l'altro nodo non le vede più. Elaborazione a lotti con commit; a ogni lotto aggiorna `data_modifica` dell'informativa, che fa da **battito** |
| BATCH-02, ripresa | Se un nodo cade, dopo **120 minuti senza battito** l'informativa `IN_ELABORAZIONE` viene ripresa da un nodo qualsiasi. Nessun duplicato: i consensi già chiusi (`data_fine` valorizzata) non vengono riselezionati |
| BATCH-02, notifiche cittadino | Prese una alla volta con lo stesso meccanismo `SKIP LOCKED` |

Conseguenze sul modello dati e sugli algoritmi:
- il battito è `data_modifica` di `cons_d_informativa`, colonna già esistente: **il modello dati non cambia** (dev BE, 21/10/2026);
- ALG01 seleziona anche le informative `IN_ELABORAZIONE` con `data_modifica` più vecchia di 120 minuti, con `FOR UPDATE SKIP LOCKED`.

Se CSI preferisse un solo nodo attivo per i batch, si disattivano sull'altro con **due variabili d'ambiente**, senza modifiche al codice. Nomi e valori delle variabili sono una scelta interna di Exprivia (decisione 21/10/2026): nessuna domanda a CSI; si comunicano solo se CSI chiederà un nodo unico.

---

## Gestione Manutenzione ASR — Start/Stop Invio (verbale 11/06/2026)

Meccanismo concordato per gestire interruzioni programmate dei sistemi ASR, in particolare durante l'allineamento di nuovi dipartimentali aziendali.

### Logica di interruzione invio

| Scenario | Comportamento CSI |
|---|---|
| ASR segnala manutenzione programmata | CSI interrompe l'invio verso quel sistema |
| Un sistema di un'azienda non funziona | CSI interrompe l'invio verso **tutti i sistemi** della stessa azienda |
| Manutenzione completata | ASR segnala fine → CSI riprende l'invio |

### Servizi start/stop esposti dal sistema

Il sistema Gestione Consensi espone servizi che permettono alle ASR di segnalare:
- **Start manutenzione**: inizio periodo di interruzione programmata
- **Stop manutenzione**: fine periodo, sistema tornato operativo

**Onere in capo all'ASR**: è l'ASR che trasmette l'avviso di manutenzione via i servizi messi a disposizione — non è CSI a rilevare il problema proattivamente.

> ⚠️ **Gap aperto:** Questi servizi start/stop non sono ancora documentati nell'SRS né nella specifica OpenAPI. Da aggiungere come nuovi endpoint.

### Impatto su webapp cittadini

Quando un'azienda ASR è in manutenzione, la **web application cittadini** mostra messaggio esplicito di impossibilità a esprimere il consenso per quella specifica azienda.

### Allineamento nuovo dipartimentale

Alla nascita di un nuovo sistema dipartimentale aziendale, il processo di allineamento tra i dipartimentali aziendali **resta in capo all'azienda**. CSI interrompe l'invio fino al completamento.

---

## ~~BATCH-03~~ — sostituito da PULL CDU-17 (✅ **confermato dal committente 20/07/2026**)

> ⛔ **Fuori dal flusso di sviluppo V1.0 (27/11/2026, [[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|risposte CSI]]):** CSI non chiede lo sviluppo dell'allineamento di un nuovo endpoint. Il pregresso lo migrano le ASR, come oggi, e CSI fa un export della base dati se un'azienda non può recuperarlo. Escono lo snapshot CDU-17 (pulsante «Scarica snapshot» in CDU-14, CSV, stati DA_ALLINEARE, IN_CORSO e COMPLETATO, blocco delle acquisizioni) e la manutenzione dell'endpoint (`IN_MANUTENZIONE`, BE-25). Resta la gestione del nuovo endpoint da back office (CDU-14). Il testo sotto resta come storia.

> ✅ **DESIGN RIVISTO E CONFERMATO — risposta MF69R68 (ex TR34/TR68) + rifacimento call CSI 20/07/2026:**
>
> BATCH-03 push è **sostituito** dalla specifica TO-BE a modello **PULL** via CDU-17 (REST snapshot paginato, SIA pulla autonomamente). Il committente ha fornito il **rifacimento completo** del caso d'uso (call 20/07/2026): blocco obbligatorio, passo 5 (notifica esito webapp), ~~servizi endpoint CRUD esposti alle aziende via API Manager~~ (il CRUD degli endpoint resta solo nella web app, CDU-14), nuovo scenario di manutenzione (`IN_MANUTENZIONE`). Vedi [ADR-006](ADR-006-batch-03-pull-cdu-17.md) — status **`accepted`**. 🆕 **06/11/2026:** in V1.0 il pull lo fa l'operatore di configurazione da CDU-14 (CSV identico all'AS-IS); niente API Manager, REST per i SIA non esposti (proposta A+D, [[wiki/docs/adr/ADR-027-architettura-senza-api-manager\|ADR-027]]).
>
> Dettaglio progettuale completo: [[wiki/concepts/alternativa-batch-03-pull\|Alternativa BATCH-03 — PULL CDU-17 (centro stella)]]. Diagrammi: [[CDU-17_diagramma-sequenza\|CDU-17]] · [[Manutenzione-endpoint_diagramma-sequenza\|Manutenzione endpoint]].

Design storico (push, deprecato):
- Trigger: nuovo endpoint ASR (`cons_t_endpoint` con `stato_allineamento=DA_ALLINEARE`)
- Azione: invia consensi esistenti al nuovo endpoint via SOAP "allineamento massivo"

> ℹ️ **AS-IS (06/11/2026):** l'allineamento massivo non era un servizio SOAP, ma un file CSV che CSI forniva su richiesta dell'ASR, solo dopo una nuova installazione (nuovo gestore aziendale o nuovo dipartimentale). Tracciato: CF, idAura, data, tipo, sottotipo, valore, codice ASR ([[wiki/sources/2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c\|documento CPROL v02c]] cap. 9).

---

## Sequenza nel ciclo di vita del consenso

```
CDU-03 (rilascio) o CDU-04/05/10/11 (modifica)
  → INSERT cons_t_consenso
  → INSERT cons_t_notifica
  → [5 min, SKIP LOCKED] BATCH-01 → SRV-03 SOAP → SIA ASR
  → al completamento di tutte le notifiche aziende (stato=COMPLETATO)
     → Notificatore di Deleghe → notifica cittadino

Informativa A scade
  → BATCH-02 → SELECT consensi ATTIVO/NEGATO legati ad A
              → legge annulla_consensi da A (informativa scaduta)
              → UPDATE cons_t_consenso (chiude record)
              → INSERT cons_t_consenso (SCADUTO o ANNULLATO, informativa A invariata)
              → [se ANNULLATO] INSERT cons_t_notifica → BATCH-01 → SIA ASR

Nuovo endpoint configurato (CDU-14 Back Office)
  → notifica out-of-band al SIA
  → SIA chiama CDU-17 GET /api/v1/consensi/snapshot (PULL paginato)
  → SIA conferma PATCH /endpoints/{id}/stato-allineamento → COMPLETATO
```

---

## Implicazioni tecniche

- Spring Boot 3: `@Scheduled` o Spring Batch per esecuzione periodica
- BATCH-01: client SOAP Apache CXF o Spring-WS
- BATCH-01 concorrenza: `SELECT FOR UPDATE SKIP LOCKED` (PostgreSQL 18 nativa) — più istanze pod sicure
- BATCH-02: usa `gen_random_uuid()` PostgreSQL 18 per UUID nuovi record storicizzati
- ~~Certificati X509 WS-Security~~ ~~Certificato client per il mutual TLS verso le ASR (uno solo per tutte) e truststore dei server ASR: richiederli a [[wiki/entities/csi-piemonte\|CSI Piemonte]] in Sprint 0 ([[wiki/sources/2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c\|documento CPROL v02c]] §10.2, corretto 06/11/2026)~~ Certificati e keystore di produzione: a cura di CSI (ST-11, 02/12/2026)
- ⚠️ **Conflict (06/11/2026):** secondo il codice, legacy e nuovo, le notifiche SRV-03/04 sono **firmate** (WS-Security), non in mutual TLS come dice la specifica. Cosa richiedere a CSI (certificato di firma, certificato client TLS o tutti e due) dipende dalla risposta di ST-11, vedi [[wiki/docs/adr/ADR-027-architettura-senza-api-manager\|ADR-027]]. ✅ Risolto 02/12/2026: si replica il vecchio sistema, notifiche firmate; certificati e configurazione TLS di produzione a cura di CSI (ST-11).
- `cons_t_batch_errori`: tabella TO-BE per tracciatura anomalie (non presente AS-IS)

---

## Punti aperti

| ID | Origine | Argomento | Stato |
|---|---|---|---|
| SC67 | Revisione SRS v3 lavorazione | Sorgente `annulla_consensi` (informativa scaduta vs nuova) in storicizzazione batch | ✅ **Risolto per via tecnica (2026-07-23):** storicizzazione ancorata all'informativa **scaduta A** (flag da A, record su A); allinea §7.2 a §6.13; nessun impatto CDU-17. SQL SRS §7.2 corretto (2026-07-23, `.md`+`.docx`, riga variazioni 1.4) |
| BATCH-01 SRV-01 vs SRV-03 | Rischio interno | Ambiguità contratto WSDL outbound | ✅ Confermato (call 20/07/2026): SRV-03/SRV-04, "solo da svecchiare"; restano nomi campi |
| BATCH-02 frequenza | SRS non specifica | Schedulazione precisa BATCH-02 | ⚪ Non vincolante (call 20/07/2026), da concordare in seguito |

---

## ADR correlati

| ADR | Decisione |
|---|---|
| [ADR-007](ADR-007-batch-01-5min-skip-locked.md) | BATCH-01 5 min con SKIP LOCKED |
| [ADR-016](ADR-016-scaduto-async-batch-02.md) | Stato SCADUTO async via BATCH-02 |
| [ADR-006](ADR-006-batch-03-pull-cdu-17.md) | BATCH-03 push → CDU-17 PULL (**accepted** — confermato 20/07/2026) |
| [ADR-012](ADR-012-notificatore-deleghe-post-completato.md) | Notifica cittadino via Notificatore di Deleghe post-COMPLETATO |
| [ADR-014](ADR-014-apache-cxf-soap-client.md) | Apache CXF client SOAP (BATCH-01 outbound) |
