---
{"dg-publish":true,"permalink":"/wiki/docs/adr/adr-028-macchina-stati-csi/","title":"Macchina a stati TO-BE del consenso — logica CSI V01 (ATT/SCA/ANN, valori SI/NO/NE)","tags":["macchina-a-stati","consenso","att","sca","ann","annullamento","batch-01","batch-02","srv-03","srv-04","logica-csi"],"dg-note-properties":{"adr":28,"title":"Macchina a stati TO-BE del consenso — logica CSI V01 (ATT/SCA/ANN, valori SI/NO/NE)","status":"accepted","date":"2026-11-27","deciders":["CSI Piemonte (Gaia Bourlot)","Exprivia (Marco Forneris, team di sviluppo)"],"supersedes":["ADR-016"],"superseded-by":[],"tags":["macchina-a-stati","consenso","att","sca","ann","annullamento","batch-01","batch-02","srv-03","srv-04","logica-csi"],"related_wiki":["[[wiki/concepts/ciclo-vita-consenso\|Ciclo di Vita del Consenso]]","[[batch-processes|Processi Batch — BATCH-01, BATCH-02, BATCH-03]]","[[wiki/concepts/informativa\|Informativa Consenso]]","[[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|Punti Aperti CSI]]"],"sources":["[[2026-11-23-passaggi-stato-consenso-csi|Passaggi di stato del consenso — logica TO-BE CSI V01]]","[[2026-11-23-risposte-csi-domande-funzionali|Risposte CSI alle domande funzionali (23/11/2026)]]","[[2026-11-27-risposte-csi-riscontro-stati-cdu17|Risposte CSI al riscontro sui passaggi di stato (27/11/2026)]]","[[2026-11-30-risposte-dev-be-stati-endpoint|Risposte al dev BE su stati, contatti endpoint e notifiche (30/11/2026)]]"]}}
---


# ADR-028: Macchina a stati TO-BE del consenso — logica CSI V01

## Status

`accepted`. CSI ha indicato la logica il 23/11/2026 (documento «Passaggi di stato CONSPREF» V01) e l'ha confermata il 27/11/2026. Exprivia ha deciso i casi che la V01 non copre il 27/11 e il 30/11/2026. Questo ADR supersede [[wiki/docs/adr/ADR-016-scaduto-async-batch-02\|ADR-016]] ed è stato scritto il 01/12/2026, durante il lint della wiki.

## Context

- **Modello precedente.** Cinque stati: NON_ESPRESSO, ATTIVO, NEGATO, SCADUTO, ANNULLATO. Alla scadenza dell'informativa BATCH-02 sceglieva SCADUTO o ANNULLATO in base al flag `annulla_consensi` ([[wiki/docs/adr/ADR-016-scaduto-async-batch-02\|ADR-016]]). Il codice S aveva due significati: record superato nell'AS-IS, SCADUTO nel TO-BE ([[wiki/sources/2026-10-27-revisione-be-slide-domande\|2026-10-27-revisione-be-slide-domande]]).
- **23/11/2026.** CSI ha inviato la logica TO-BE V01 ([[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]]). L'abbiamo adottata come riferimento lo stesso giorno e abbiamo raccolto i dettagli aperti in ST-18.
- **27/11/2026.** Le risposte CSI ([[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|2026-11-27-risposte-csi-riscontro-stati-cdu17]]) chiudono ST-18, salvo l'avviso UNP al cittadino.
- **02/12/2026.** Chiuso anche l'avviso UNP: lo prevede il requisito CSI V03.
- **30/11/2026.** Il dev BE ha adeguato il backend e ha chiesto come trattare i casi che la V01 non descrive ([[wiki/sources/2026-11-30-risposte-dev-be-stati-endpoint\|2026-11-30-risposte-dev-be-stati-endpoint]]).

## Decision

Adottiamo la macchina a stati della logica CSI V01. Stato e valore sono separati.

**Stati e valori**
- **ATT (attivo):** consenso espresso in vigore, con valore SI o NO.
- **SCA (scaduto):** record superato da una variazione. Conserva il suo valore, SI o NO.
- **ANN (annullato):** l'informativa è cambiata e il valore diventa NE (non espresso). A video il consenso appare come mai espresso.
- **Mai espresso:** nessun record.
- Non esistono più NEGATO, REVOCATO, STORICO, lo SCADUTO per scadenza dell'informativa e il flag `annulla_consensi`.
- Il consenso in vigore è il record con la data di fine vuota.

**Passaggi**
- **Prima espressione:** nuovo record ATT/SI oppure ATT/NO.
- **Variazione sì ↔ no:** il record in vigore passa a SCA con il suo valore e la data di modifica, e nasce un nuovo record ATT. Vale [[wiki/docs/adr/ADR-015-storicizzazione-immutabile\|ADR-015]].
- **Cambio di informativa:** BATCH-02 porta in ANN/NE tutti i consensi ATT collegati. L'aggiornamento avviene sullo stesso record, con la data di modifica: è l'eccezione ad ADR-015 confermata da CSI il 27/11. Prima dell'aggiornamento il record ATT viene copiato in `cons_s_consenso`. Il record ANN/NE resta con `data_fine` NULL (scelta utente del 27/11).
- **Consenso annullato ed espresso di nuovo:** il record ANN/NE resta ANN/NE, riceve la data di fine e nasce il nuovo ATT. Lo storico mostra così l'annullamento; nella V01 la combinazione SCA/NE non esiste. Le query sugli annullati in vigore devono filtrare anche sulla data di fine vuota (decisione Exprivia, 30/11).

**Messaggi verso le aziende (BATCH-01, decisioni Exprivia)**
- **Primo no:** SRV-03 (acquisizione) con valore NO.
- **Da no a sì:** SRV-03 con valore SI.
- **Da sì a no:** SRV-04 (revoca), come nel vecchio sistema (30/11/2026).
- **Annullamento:** SRV-04, perché scaduto e annullato sono congrui con la revoca (27/11/2026). Il valore indicato dalla V01 è NE.

**A carico di CSI**
- Migrazione dei dati vecchi (codici AS-IS, compresi i record R) ai codici e valori TO-BE.
- Accettazione del valore NE da parte delle aziende.
- Stati esposti dal SOAP `ConsensoBeService` verso la Webapp Cittadino.

## Consequences

### Positive
- Un solo modello di stati per cittadino, operatore e aziende, coerente con «una sola logica» della [[wiki/sources/2026-11-05-call-csi-analisi-dubbi\|call CSI del 05/11/2026]].
- Stato e valore distinti: sparisce il doppio significato di S.
- BATCH-02 più semplice: niente flag `annulla_consensi` e niente scelta tra SCADUTO e ANNULLATO.
- Verso le aziende si usano i messaggi SRV-03/SRV-04 esistenti, senza servizi nuovi.

### Negative
- Eccezione ad ADR-015 per l'annullamento: il valore precedente resta solo nella copia in `cons_s_consenso`.
- L'SRS, fermo alla rev. 1.29, va adeguato: §5.2, CDU-09/10/13, BATCH-02 (ALG02), §7.1.
- Dipendenze da CSI per la migrazione dei dati e per l'accettazione di NE da parte delle aziende.

### Neutral
- Il consenso permanente CPROL non ha data di fine e non viene mai annullato ([[wiki/sources/2026-10-28-call-csi-analisi-dubbi\|call CSI 28/10/2026]]).
- CDU-10 «Modifica consenso» resta una funzione separata (27/11/2026).

## Alternatives considered

| Alternativa | Motivo scarto |
|---|---|
| Proposta Exprivia del 23/11: chiudere il record ATT come SCA con il suo valore e creare un nuovo record ANN/NE (rispetta ADR-015) | Respinta da CSI il 27/11: vale lo schema V01 |
| Regola «ANNULLATO notificato alle aziende come NO» (SRS rev. 1.28, già in DEV) | Respinta da CSI il 23/11 (risposta 2.1): stato e valore sono distinti |
| Mantenere ADR-016 (SCADUTO o ANNULLATO secondo `annulla_consensi`) | Superata dalla logica V01 |
| Consenso annullato ed espresso di nuovo: chiudere il record come SCA | SCA/NE non esiste nello schema V01 (30/11) |
| Da sì a no inviato come acquisizione SRV-03 con valore NO (comportamento del codice al 30/11) | Le aziende dovrebbero adeguarsi; scelto SRV-04 come nel vecchio sistema |

## Open issues

- ~~Avviso UNP al cittadino sull'annullamento: aperto (ST-18).~~ Chiuso il 02/12/2026: si fa, requisito CSI V03.
- Accettazione di NE da parte delle aziende e stati su `ConsensoBeService`: a carico di CSI.
- Allineamento dell'SRS: da decidere.

## References

- [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|2026-11-23-passaggi-stato-consenso-csi]] · [[wiki/sources/2026-11-23-risposte-csi-domande-funzionali\|2026-11-23-risposte-csi-domande-funzionali]] · [[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|2026-11-27-risposte-csi-riscontro-stati-cdu17]] · [[wiki/sources/2026-11-30-risposte-dev-be-stati-endpoint\|2026-11-30-risposte-dev-be-stati-endpoint]]
- [[wiki/concepts/ciclo-vita-consenso\|Ciclo di Vita del Consenso]] · [[wiki/concepts/batch-processes\|Processi Batch]] §BATCH-01, §BATCH-02 · [[wiki/concepts/informativa\|Informativa Consenso]]
- [[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|Punti Aperti CSI]]: ST-18, ST-19, BAT-03
- Correlati: [[wiki/docs/adr/ADR-015-storicizzazione-immutabile\|ADR-015]] (eccezione), [[wiki/docs/adr/ADR-016-scaduto-async-batch-02\|ADR-016]] (superato), [[wiki/docs/adr/ADR-007-batch-01-5min-skip-locked\|ADR-007]] (BATCH-01)
