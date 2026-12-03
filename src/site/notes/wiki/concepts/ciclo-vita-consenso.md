---
{"dg-publish":true,"permalink":"/wiki/concepts/ciclo-vita-consenso/","title":"Ciclo di Vita del Consenso","tags":["macchina-a-stati","consenso","business-logic","gestione-consensi","terminologia-ui","mf9","mf11","mf14"],"dg-note-properties":{"title":"Ciclo di Vita del Consenso","aliases":["Ciclo di Vita del Consenso"],"type":"concept","tags":["macchina-a-stati","consenso","business-logic","gestione-consensi","terminologia-ui","mf9","mf11","mf14"],"created":"2026-05-05","updated":"2026-12-02","sources":["2026-03-02-conspref-srs-v1-revised","2023-09-01-conspref-srs-01-v03","2026-11-23-passaggi-stato-consenso-csi","2026-11-23-risposte-csi-domande-funzionali","2026-11-27-risposte-csi-riscontro-stati-cdu17","2026-11-30-risposte-dev-be-stati-endpoint"],"related":["[[Gestione Consensi - Applicativo]]","[[2026-11-23-passaggi-stato-consenso-csi|Passaggi di stato del consenso — logica TO-BE CSI V01]]","[[ADR-028-macchina-stati-csi|ADR-028 — Macchina a stati TO-BE (logica CSI V01)]]","[[2026-03-02-conspref-srs-v1-revised|CONSPREF-SRS-V1.0 revised bozza v2]]","[[wiki/concepts/composizione-dinamica-form-consenso\|Composizione Dinamica Form Consenso — Single Source of Truth]]","[[analysis-2026-05-14-risposte-mf-srs-v3]]"]}}
---


# Ciclo di Vita del Consenso

Macchina a stati che governa ogni consenso espresso nel sistema [[wiki/concepts/gestione-consensi-applicativo\|Gestione Consensi - Applicativo]]. **Channel-agnostic** — la macchina a stati backend resta valida indipendentemente da quale webapp è in scope di sviluppo.

> 🔴 **Perimetro progetto (call CSI 06/08/2026, [[wiki/docs/adr/ADR-021-perimetro-solo-operatore\|ADR-021]]):** questo progetto sviluppa **solo la Webapp Operatore**. Le righe/riferimenti "Citt" sotto restano come contesto (la macchina a stati è la stessa), ma non descrivono un deliverable di questo progetto.

> 🆕 **Ambito di SCADUTO e ANNULLATO ([[wiki/sources/2026-10-28-call-csi-analisi-dubbi\|call CSI 28/10/2026]]):** verso le aziende il contratto AS-IS (`ConsprefService`, SRV-03/04) conosce solo **SÌ e NO** e non cambia, quindi nessuno stato nuovo viene comunicato alle aziende. Il **consenso permanente al ritiro referti online** (informativa generale CPROL) non ha data di fine e al massimo diventa NO: mai SCADUTO né ANNULLATO. Il ciclo di vita completo vale per i **nuovi consensi** (scadenza dell'informativa). L'invio a sistemi terzi e i servizi di divulgazione sono **fuori perimetro**. Risposta data a voce: conferma scritta di CSI in corso (BAT-03). SRS rev. 1.25.
>
> ⚠️ **Conflict:** [[wiki/sources/2026-10-28-call-csi-analisi-dubbi\|call CSI 28/10]] dice «verso le aziende solo SÌ/NO»; la [[wiki/sources/2026-11-23-risposte-csi-domande-funzionali\|risposta scritta CSI del 23/11/2026]] (2.1) respinge la regola «ANNULLATO inviato come NO», e la [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|logica CSI V01]] notifica alle aziende il valore NE. Sull'invio ai terzi: per CSI i «fruitori terzi» sono le ASR, già in perimetro. Vale la logica CSI, vedi riquadro «Logica TO-BE CSI 23/11/2026».

> 🆕 **Logica TO-BE CSI 23/11/2026 — macchina a stati ([[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|Passaggi di stato V01]]), adottata come TO-BE; formalizzata in [[wiki/docs/adr/ADR-028-macchina-stati-csi\|ADR-028]]; dettagli chiariti il 27/11/2026 ([[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|risposte CSI]]), l'avviso UNP al cittadino sull'annullamento si fa (requisito CSI V03, 02/12/2026):**
> - Stato e valore separati. Stati: **ATT** (attivo, SI o NO), **SCA** (record superato da una variazione, tiene il suo valore), **ANN** (informativa variata, valore NE).
> - Mai espresso = nessun record. Prima espressione: ATT/SI o ATT/NO.
> - Variazione sì ↔ no: il record precedente passa a SCA con il suo valore, il nuovo record è ATT.
> - Cambio informativa con annullamento: un batch porta tutti gli ATT in ANN/NE; a video il consenso è come mai espresso; si notifica alle aziende con valore NE; i record SCA non cambiano.
> - Annullamento sullo **stesso record**: ATT/SI → ANN/NE con la data di modifica, come nello schema V01 (confermato da CSI il 27/11; eccezione ad [[wiki/docs/adr/ADR-015-storicizzazione-immutabile\|ADR-015]]). Notifica alle aziende con **SRV-04** (decisione Exprivia del 27/11); l'accettazione di NE e gli stati su `ConsensoBeService` sono a carico di CSI. Codici ATT, SCA, ANN e valori SI, NO, NE; la migrazione dei dati vecchi, compresi i record R, è a carico di CSI.
> - 🆕 **Messaggi verso le aziende (decisione Exprivia del 30/11/2026, [[wiki/sources/2026-11-30-risposte-dev-be-stati-endpoint\|risposte al dev BE]]):** sì → no con la revoca **SRV-04**, come nel vecchio sistema; primo no su un consenso mai espresso e no → sì con l'acquisizione **SRV-03** (valore NO o SI). Lo schema V01 non indica il messaggio; nel DB non cambia niente.
> - 🆕 **Annullato e poi espresso di nuovo (decisione Exprivia del 30/11/2026):** il record resta **ANN/NE** e riceve solo la data di fine; nasce il nuovo ATT. Non passa a SCA: nello schema V01 SCA ha sempre valore SI o NO. In vigore resta il record con la data di fine vuota. Caso non descritto dalla V01: la logica la propone Exprivia, senza domande a CSI.
> - Senza flag `annulla_consensi`: al cambio di informativa l'annullamento è un processo automatico (mail di risposta, 2.1).
> - Stati esposti su tutti e due i servizi verso cittadino e operatore, SOAP e REST ([[wiki/sources/2026-11-23-risposte-csi-domande-funzionali\|risposta 2.3]]).
>
> Differenze con le regole precedenti di questa pagina, superate dalla logica CSI (le regole sotto restano come storia finché la pagina non viene riscritta):
> > ⚠️ **Conflict:** [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|2026-11-05-call-csi-analisi-dubbi]] (S chiuso → STORICO, SCADUTO solo per scadenza vera) e la regola 27/10 (SCADUTO aperto da BATCH-02 = valore valido da riaccettare); [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]]: SCA = solo record superato, nessuno SCADUTO per scadenza dell'informativa. Vale la logica CSI.
> > ⚠️ **Conflict:** [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|2026-11-05-call-csi-analisi-dubbi]] (REVOCATO solo sì → no) e ST-17 del 18/11 (Webapp Operatore scrive R/NO); [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]]: niente REVOCATO né NEGATO, sì → no = SCA/SI + ATT/NO. Vale la logica CSI. ✅ Risolto 27/11/2026: migrazione dei record R a carico di CSI; ST-17 superata dai codici TO-BE.
> > ⚠️ **Conflict:** [[wiki/docs/adr/ADR-015-storicizzazione-immutabile\|ADR-015]] (nessuna sovrascrittura, si chiude e si crea); [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]]: l'annullamento modifica lo stesso record (ATT/SI → ANN/NE). ✅ Risolto 27/11/2026: CSI conferma lo schema V01 (stesso record), eccezione ad ADR-015.
> > ⚠️ **Conflict:** [[wiki/sources/2026-11-23-risposte-csi-domande-funzionali\|risposta 2.1]] («rimane il valore del cittadino, lo stato diventa NE»); [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]] (stato ANN, valore NE). ✅ Risolto 27/11/2026: vale il documento (ANN/NE); la proposta Exprivia di conservare il sì in un record SCA è respinta.
> > ⚠️ **Conflict:** [[wiki/sources/2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c\|documento CPROL v02c]] (notifiche SRV-03 solo SI/NO) e [[wiki/sources/2026-10-27-revisione-be-slide-domande\|2026-10-27-revisione-be-slide-domande]] (nessuno stato nuovo nel contratto SOAP); [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]] e risposta 2.3: NE notificato alle aziende, stati su SOAP e REST. Vale la logica CSI. ✅ Risolto 27/11/2026: annullamento con SRV-04 (decisione Exprivia); accettazione di NE e stati su `ConsensoBeService` a carico di CSI.
> > ⚠️ **Conflict:** regola attuale (SCADUTO o ANNULLATO secondo il flag `annulla_consensi`); [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]]: flag eliminato, al cambio di informativa l'annullamento è automatico. Vale la logica CSI.

---

## Terminologia UI vs tecnica (MF9R8 — SRS v3)

| Termine UI (acconsento/nego) | Valore tecnico DB | Codice in API REST |
|---|---|---|
| "acconsento" | `ATTIVO` | `"valore_consenso": "SI"` (+ `"stato_consenso": "ATTIVO"`) |
| "nego" | `NEGATO` | `"valore_consenso": "NO"` (+ `"stato_consenso": "NEGATO"`) |

> ⚠️ I termini visibili all'utente nell'interfaccia sono **"acconsento"** e **"nego"** (decisione MF9R8). I termini tecnici `ATTIVO`/`NEGATO` restano invariati a livello DB, API e tracciatura. Sostituire ogni occorrenza "Accettato/Negato" nelle UI mockup e documentazione utente.

---

## Transizioni degli stati (aggiornato MF11/MF14)

Il diagramma degli stati è nell'SRS v10, §5.2.

**Transizioni dirette ATTIVO ↔ NEGATO (MF11R10 + MF14R12):**
- ATTIVO → NEGATO: cambio valore via webapp cittadino (❌ fuori scope, CDU-04) o operatore (✅ in scope, CDU-05/CDU-11). Nessuna riaccettazione informativa richiesta finché l'informativa è quella corrente.
- NEGATO → ATTIVO: simmetrica.

> 🆕 **Primo «no» e «revocato» (call CSI 05/11/2026, indicazione a voce):**
> - **AS-IS:** il primo «no» del cittadino è salvato come A/NO (stato attivo, valore NO). A video conta il valore: si vede come «negato» e si può portare a «sì». L'ha verificato Sabina la mattina del 05/11.
> - **R/NO** nella decodifica significa «revocato». Se il primo «no» venisse salvato come R/NO, il cittadino lo vedrebbe «revocato» senza aver mai detto sì: CSI lo considera un baco da chiudere.
> - **TO-BE voluto:**
>   - il primo «no» è NEGATO e si può portare a «sì»;
>   - REVOCATO è solo il passaggio da sì a no, tracciando chi l'ha fatto (cittadino o operatore);
>   - il ciclo di vita deve dire se il consenso era nato «no» o lo è diventato;
>   - resta l'unione stato + valore (`cons_d_stato`, `cons_d_valore`).
> - **Verificato (dev BE, 16/11/2026):** il motore TO-BE (ALG02) leggeva A/NO come ATTIVO e rifiutava il passaggio a «sì» (differenza 2). Decisione: un record A con valore NO si legge come NEGATO nella Webapp Operatore e nel SOAP delle aziende; il passaggio a «sì» chiude il record e scrive A/SI, come la Webapp Cittadino. La Webapp Cittadino legge i codici del DB e non cambia.
> - **SOAP delle aziende come nel vecchio sistema (16/11/2026):** senza un consenso in vigore l'acquisizione scrive A con il valore ricevuto, quindi A/NO nasce solo come primo «no». Con un consenso in vigore è ammesso solo il passaggio da no a sì. La revoca è ammessa solo su un SI e scrive R/NO. La revoca su un consenso SCADUTO o ANNULLATO è rifiutata con CONS.E10 (consenso non trovato), senza scritture né notifiche: nel vecchio sistema la revoca cercava solo i consensi A o R, quindi uno S non veniva trovato; ANNULLATO non esisteva (dev BE, 18/11/2026, codice provato). Per le aziende il vecchio sistema è già coerente con CSI («revocato» = da sì a no). R/NO c'è già nei dati del vecchio sistema (revoche delle aziende, passaggi da SI a NO dalla Webapp Cittadino e dal vecchio back office).
> - **Webapp Operatore come il vecchio back office (verifica sui sorgenti del dev BE, 16/11/2026):** il primo «no» scrive R/NO, il passaggio da sì a no scrive R/NO, il passaggio da no a sì scrive A/SI. A/NO nasce solo dalla Webapp Cittadino (SANSOL) e dall'acquisizione delle aziende. Il cittadino vede quindi «revocato» un primo «no» dato all'operatore: è il caso che CSI ha indicato come baco il 05/11. In V1.0 resta così (ST-17 chiuso il 18/11 con il comportamento del vecchio sistema).
> - Dettaglio: `presentazione/Specifica-tecnica_form-dinamico_2026-10-29.md` 0.3, regole BE 7 e 10.
>
> Fonte: [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|2026-11-05-call-csi-analisi-dubbi]].

---

## Semantica degli stati

| Stato (tecnico) | UI label | Significato | Notifica ASR? |
|---|---|---|---|
| `NON_ESPRESSO` | (vuoto / "non espresso") | Mai espresso | No |
| `ATTIVO` | "acconsento" | Espresso con SI | Sì (al cambiamento) |
| `NEGATO` | "nego" | Espresso con NO | Sì (al cambiamento) |
| `SCADUTO` | "scaduto" | Informativa cambiata, annulla=NO, valore ancora valido | **No** |
| `ANNULLATO` | "annullato" | Informativa cambiata, annulla=SI, consenso nullo | **Sì** |

> 🆕 **NON ESPRESSO: record o assenza di record? (call CSI 05/11/2026, da decidere al fornitore)**
> - Oggi è nella decodifica, ma nel DB non ci sono record con questo stato. È lo stato di partenza: dopo un sì o un no non ci si torna.
> - **Casi da gestire:**
>   - consenso regionale per le aziende A, B e C, espresso solo per A e B;
>   - azienda aggiunta dopo che il cittadino si è già espresso.
> - **Posizione emersa:** non esprimersi per scelta e non sapere che l'azienda c'era hanno lo stesso risultato, «non espresso». Diverso è il «no» voluto.
> - In ogni caso il «non espresso» va mostrato: se non è un record, va ricavato dall'assenza (outer join sulle aziende del consenso).
> - **Da decidere:**
>   - se scriverlo come record (per esempio come valore di default nel JSON, subito ricoperto);
>   - oppure lasciarlo come stato iniziale implicito, senza record. In questo caso la macchina a stati resta più semplice (Tommaso).
> - 🆕 **Documento CPROL v02c (06/11/2026):** nel contratto di `ConsprefService` (SRV-01) il valore `NE` (non espresso) è ammesso in ingresso, insieme a `SI` e `NO`. Le notifiche alle aziende (SRV-03) portano solo `SI` e `NO`. Qualunque sia la scelta, il backend deve accettare `NE` in SRV-01 come oggi e non notificarlo. Da chiedere a CSI cosa fa oggi il legacy con un `NE` ricevuto: scrive un record, lo ignora o dà errore. Fonte: [[wiki/sources/2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c\|2019-05-01-specifica-ws-consenso-regionale-aziendale-v02c]].
> - 🆕 **Logica CSI 23/11/2026 (chiude ST-05):** mai espresso = nessun record in `T_CONSENSI`; NE compare solo come valore di un consenso annullato (ANN/NE). Vedi [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]].
>
> Fonte: [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|2026-11-05-call-csi-analisi-dubbi]].

> 🆕 **Chiarimenti dev BE (27/10/2026, SRS §5.1 rev. 1.20)** ([[wiki/sources/2026-10-27-revisione-be-slide-domande\|2026-10-27-revisione-be-slide-domande]]):
> - **`SCADUTO` ha due significati**, distinti solo da `data_fine`. *Record chiuso* (`data_fine` valorizzata): "record superato", come nell'AS-IS, impostato a ogni variazione per compatibilità con i canali SOAP legacy (`ConsprefService`, `ConsensoBeService`), che considerano corrente ogni record A/R senza guardare la data di fine. *Record aperto* (`data_fine` nulla), creato solo da BATCH-02: SCADUTO TO-BE, consenso vigente da riaccettare.
> - **Regola:** il consenso vigente è sempre e solo quello con `data_fine` nulla. CDU-15 e CDU-17 filtrano su `data_fine IS NULL`.
> - **`ANNULLATO` resta aperto per design** (`data_fine` nulla): è lo stato corrente da cui si riesprime il consenso (CDU-09/10), ma copia il valore del record precedente, quindi non è un consenso valido.
> - **Inserimento su SCADUTO/ANNULLATO** (qualsiasi canale): chiude sempre il record e crea il nuovo sull'informativa corrente, anche a valore invariato (l'inserimento è la riaccettazione, CDU-10). "Stesso valore, nessuna azione" vale solo per ATTIVO/NEGATO.
> - **Snapshot CDU-17:** restituisce ATTIVO, NEGATO e SCADUTO; non ANNULLATO.

> 🆕 **Call CSI 05/11/2026, indicazione a voce da confermare nella macchina a stati TO-BE:** CSI riconosce il doppio significato di S come un problema da risolvere.
> - **S su un record chiuso diventa STORICO:** si cambia la descrizione oppure il record si sposta in una tabella storica. È la chiusura di un record superato, non una scadenza.
> - **SCADUTO resta solo per la scadenza vera,** forse con più tipi: per termine, per cessazione, per scadenza dell'informativa. Secondo Sabina resta nella stessa tabella, perché si agisce ancora su quei record.
> - **ANNULLATO** resta lo stato legato al flag `annulla_consensi` dell'informativa.
>
> Da approfondire in un'ora tra Marco, Sabina e Manuela, poi nell'incontro tecnico sugli stati. Fino ad allora vale la regola del 27/10: il consenso in vigore è il record con `data_fine` nulla. Fonte: [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|2026-11-05-call-csi-analisi-dubbi]].

---

## Regola fondamentale — No sovrascrittura

**Ogni variazione NON sovrascrive il record precedente.**
- Record esistente: `UPDATE data_fine = NOW()`
- Copia storica: `INSERT in cons_s_consenso`
- Nuovo stato: `INSERT in cons_t_consenso`

Garantisce storia completa degli atti di consenso. Vale anche per le transizioni dirette ATTIVO↔NEGATO: si chiude il record corrente e si inserisce un nuovo record con il nuovo valore.

> 🆕 **Call CSI 05/11/2026:**
> - **Non ci sono due record in vigore sullo stesso consenso:** vale sempre l'ultimo. Il caso tipico è il cittadino che si esprime allo sportello e subito dopo cambia idea online. Il record precedente si chiude (oggi con S) e resta come storia: si tengono entrambe le registrazioni.
> - **Sul record chiuso non si aggiorna chi ha agito:** resta l'autore originale. Se lo si sovrascrivesse, sembrerebbe che anche il valore precedente l'avesse dato chi ha fatto la modifica. CSI (Sabina) propone di mantenerlo così nel TO-BE.
> - **Chi ha fatto la nuova scrittura** è tracciato sul nuovo record, con il codice fonte (`WA_CITT` Webapp Cittadino, `WA_PASS` Punto Assistito, codice ISTAT per aziende e LIS) e il CF.
>
> Fonte: [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|2026-11-05-call-csi-analisi-dubbi]].

---

## Logica CDU (aggiornata MF45)

| CDU | Stato di partenza | Azione | Richiede riaccettazione informativa? | Lato | Scope sviluppo |
|---|---|---|---|---|---|
| CDU-03 | NON_ESPRESSO | Rilascio | **Sì** — lettura + checkbox presa visione | Citt (❌ OUT) + Op (via CDU-09, ✅ IN) | Parziale — solo Op |
| CDU-04 | SCADUTO | Modifica con riaccettazione | **Sì** — nuova informativa | Citt (❌ OUT) + Op (via CDU-10, ✅ IN) | Parziale — solo Op |
| CDU-04 | ANNULLATO | Modifica come rilascio ex-novo | **Sì** — come rilascio ex-novo | Citt (❌ OUT) + Op (via CDU-10, ✅ IN) | Parziale — solo Op |
| CDU-04 | ATTIVO / NEGATO | Cambio valore (UI cittadino inglobata in CDU-04 — MF45) | **No** | Citt | ❌ **OUT** (interamente cittadino) |
| CDU-05 | ATTIVO o NEGATO | Cambio valore | **No** | **Solo Op** | ✅ **IN** |
| CDU-09/10/11 | qualsiasi | Equivalenti operatore di CDU-03/04/05 | Variabile | Op | ✅ **IN** — unico canale in scope |

> **Nota MF45R44 (storico):** lato **webapp Cittadino**, CDU-05 NON è caso d'uso separato — il flusso "cambio valore" è inglobato in CDU-04 (pulsante unico "Salva", decisione [[wiki/docs/adr/ADR-011-merge-cdu-04-05-cittadino\|ADR-011]], **superseded**). La distinzione CDU-04/CDU-05 è rilevante solo lato **Operatore** (in scope) e per la logica interna di tracciatura.
>
> 🔴 **Perimetro (06/08/2026, precisato 22/09/2026):** le righe "Citt" sono fuori perimetro **come frontend** — [[wiki/docs/adr/ADR-021-perimetro-solo-operatore\|ADR-021]]. Solo CDU-09/10/11 (Operatore) producono interfaccia da costruire. La **logica di ciclo di vita descritta in quelle righe resta in perimetro lato backend**: il BE è unico, serve anche la Webapp Cittadino, e va migrato a iso-funzionalità.

---

## Trigger batch

| Evento | Batch | Risultato |
|---|---|---|
| Nuovo consenso espresso o variazione | → record in `cons_t_notifica` | [[wiki/concepts/batch-processes\|Processi Batch — BATCH-01, BATCH-02, BATCH-03]] BATCH-01 invia alle ASR ogni 5 min (con `SELECT FOR UPDATE SKIP LOCKED`) |
| Informativa scaduta | BATCH-02 | Consensi → SCADUTO o ANNULLATO (SQL canonico in [[wiki/concepts/batch-processes\|Processi Batch — BATCH-01, BATCH-02, BATCH-03]] MF66) |
| Nuovo endpoint configurato | ~~BATCH-03 push~~ → **PULL CDU-17** | Allineamento on-demand via [[wiki/concepts/alternativa-batch-03-pull\|Alternativa BATCH-03 — PULL CDU-17 (centro stella)]] |

---

## Consenso aziendale — caso speciale CDU-04

> 🆕 **Tipi di consenso (call CSI 05/11/2026):** in futuro i tipi possibili sono nazionale, regionale e aziendale. Oggi esiste solo CPROL (aziendale). Possibile il consenso alla sperimentazione (Città della Salute). Fonte: [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|2026-11-05-call-csi-analisi-dubbi]].

Se anche solo **1 consenso** di un cittadino per un'ASR è SCADUTO o ANNULLATO → il cittadino deve riaccettare le informative di **tutte** le ASR per quel tipo consenso.

**Visualizzazione informativa per azienda (MF28R27):** quando il consenso aziendale ha informativa specifica per ente, l'UI deve consentire la visualizzazione dell'informativa della singola azienda **prima** della raccolta del consenso per quell'azienda. Vedi [[wiki/concepts/composizione-dinamica-form-consenso\|Composizione Dinamica Form Consenso — Single Source of Truth]] §2.3.

---

## ADR correlati

| ADR | Decisione |
|---|---|
| [ADR-015](ADR-015-storicizzazione-immutabile.md) | Storicizzazione immutabile (no sovrascrittura) |
| [ADR-016](ADR-016-scaduto-async-batch-02.md) | Stato SCADUTO async via BATCH-02 |
| [ADR-011](ADR-011-merge-cdu-04-05-cittadino.md) | Merge CDU-04/05 lato Cittadino (transizioni dirette ATTIVO↔NEGATO) — **superseded** da ADR-021 |
| [ADR-021](ADR-021-perimetro-solo-operatore.md) | Perimetro progetto: solo Webapp Operatore |
