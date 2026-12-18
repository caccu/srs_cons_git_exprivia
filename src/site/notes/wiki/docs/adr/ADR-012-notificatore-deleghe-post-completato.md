---
{"dg-publish":true,"permalink":"/wiki/docs/adr/adr-012-notificatore-deleghe-post-completato/","title":"Notifica cittadino post-acquisizione via Notificatore di Deleghe (NON UNP), dopo COMPLETATO","tags":["notifica","notificatore-deleghe","unp","mf33","batch-01","timing"],"dg-note-properties":{"adr":12,"title":"Notifica cittadino post-acquisizione via Notificatore di Deleghe (NON UNP), dopo COMPLETATO","status":"accepted","date":"2026-05-14","deciders":["Marco Forneris","Exprivia"],"supersedes":[],"superseded-by":[],"tags":["notifica","notificatore-deleghe","unp","mf33","batch-01","timing"],"related_wiki":["[[Sistemi Esterni Integrati]]","[[wiki/concepts/batch-processes\|Processi Batch — BATCH-01, BATCH-02, BATCH-03]]","[[Gestione Consensi - Applicativo]]"],"sources":["[[wiki/analyses/analysis-2026-05-14-risposte-mf-srs-v3\|Risposte MF SRS v3]] MF33R31"]}}
---


# ADR-012: Notifica cittadino via Notificatore di Deleghe post-COMPLETATO

> 🆕 **18/12/2026 (CSI, [[wiki/sources/2026-12-18-commenti-csi-deck-v3\|2026-12-18-commenti-csi-deck-v3]]):** il «Notificatore di Deleghe» non esiste: il servizio è il **Notificatore cittadini** (`notify-mb`), che invia notifiche a tutti i servizi online (SoL). Nelle pagine resta il nome storico.

## Status

`accepted` — decisione MF33R31 sulla revisione SRS v3.

> ⚠️ **Conflict (21/10/2026):** [[wiki/sources/2026-10-21-riscontro-dev-deployment-to-be\|riscontro del team di sviluppo]]: nel legacy esiste **un solo notificatore**, `notify.csi.it/notify-mb` («Notificatore Regionale», documentazione UNP). Lo usa `consprefnotifica` per confermare al cittadino l'invio alle aziende, cioè proprio la notifica post-COMPLETATO di questo ADR. Non c'è un client separato per un «Notificatore di Deleghe». [[wiki/entities/csi-piemonte\|CSI Piemonte]] (06/08/2026) lo dà come legacy riciclato. Se `notify-mb` è il Notificatore di Deleghe, la distinzione UNP/Deleghe di questo ADR va rivista; altrimenti il client va scritto da zero. Nel codice nuovo l'avviso non è ancora sviluppato. ~~Unresolved — tracker INT-10.~~ ✅ **Risolto 20/11/2026 (INT-10):** un collega Exprivia che ha lavorato su un altro progetto CSI conferma che il Notificatore di Deleghe è `notify-mb`. Non sono due servizi diversi: l'avviso dopo COMPLETATO riusa il client già sviluppato.
>
> 🔄 **Verifica codice (dev BE, 22/10/2026):** un solo notificatore nel legacy, `notify-mb` (`/api/v1/topics/messages`, token nell'header `x-authentication`), usato da `consprefnotifica` per l'avviso al cittadino; nessun client «Notificatore di Deleghe». Il client UNP di BATCH-02 usa la stessa API: l'avviso post-COMPLETATO si può realizzare riusandolo, senza un client nuovo. Resta a CSI confermare se il «Notificatore di Deleghe» è lo stesso servizio con altro nome ([[wiki/sources/2026-10-22-domande-dev-be-unp-cdu-02-08\|fonte]]).

## Context

A valle di un atto di consenso del cittadino (CDU-03 rilascio o CDU-04/05 modifica/cambio valore), il sistema deve notificare al cittadino (~~cittadino/delegato~~: solo al cittadino, come il requisito V03 e il vecchio sistema, 15/12/2026) l'avvenuta acquisizione.

CSI Piemonte dispone di due servizi di notifica distinti:

| Servizio | Scopo principale |
|---|---|
| **Notificatore UNP** (User Notification Platform) | Notifiche applicative generiche multi-canale (email, push, AppIO). Documentato su `gitlab.csi.it/user-notification-platform/unpdocumentazione` |
| **Notificatore di Deleghe** | Servizio dedicato alle conferme nell'ambito atti formali (rilascio/modifica consensi e deleghe) |

Confondere i due porta a:
- Onboarding del servizio sbagliato (credenziali, spec, ticket di accesso)
- Documentazione SRS ambigua sul canale (sezioni §3 e §7 ne risentono)
- Implementazione client REST verso endpoint non corretti

Inoltre, il **timing** della notifica al cittadino è critico: non deve partire prima che le notifiche alle ASR (BATCH-01) siano confermate `COMPLETATO`, altrimenti il cittadino potrebbe ricevere conferma di un atto che il SIA della propria ASR non ha ancora ricevuto.

## Decision

Notifica cittadino post-acquisizione:
- **Canale: Notificatore di Deleghe** (NON Notificatore UNP) 🆕 20/11/2026: il Notificatore di Deleghe è `notify-mb`, la stessa API del client UNP di BATCH-02 (INT-10). Il timing resta invariato.
- **Timing: parte SOLO dopo conferma notifica alle aziende** — quando tutti i record `cons_t_notifica` ~~per la variazione~~ di un record di consenso raggiungono `INVIATO`/`COMPLETATO` lato BATCH-01. 🆕 15/12/2026: un avviso per ogni record, come il codice di oggi; i record dello stesso cittadino pronti nello stesso giro del batch danno un solo avviso, quindi più avvisi arrivano solo se le aziende ricevono in giri diversi (nessuno sviluppo nuovo, [[wiki/sources/2026-12-15-risposte-domande-chiusura-henri\|2026-12-15-risposte-domande-chiusura-henri]]).

Documentazione obbligatoria:
- ~~Distinguere chiaramente Notificatore di Deleghe vs UNP in SRS §3 e §7 (sezione notifiche)~~ superato: sono lo stesso servizio (INT-10, 20/11/2026); l'SRS va corretto nell'allineamento pendente.
- Wiki [[wiki/concepts/sistemi-esterni-integrati\|Sistemi Esterni Integrati]] entries separate per i due servizi

## Consequences

### Positive
- Cittadino riceve conferma solo quando l'atto è effettivamente propagato (no race condition percepita)
- Allineamento con altri servizi sanità che usano Notificatore di Deleghe per atti formali
- Notificatore UNP riservato a notifiche generiche (es. promemoria, comunicazioni). 🔄 **Precisazione 22/10/2026:** nessuna notifica generica è prevista in V1.0; UNP serve solo per la notifica ANNULLATO di BATCH-02 ([[wiki/sources/2026-10-22-domande-dev-be-unp-cdu-02-08\|BE-09]])

### Negative
- **Dipendenza temporale stretta** fra BATCH-01 e notifica cittadino — se BATCH-01 ritarda/fallisce, anche la notifica cittadino è ritardata
- Necessario monitoraggio orchestrazione (quando tutti i record `cons_t_notifica` per una variazione sono COMPLETATO → trigger notifica)
- ~~Approvvigionamento Notificatore di Deleghe da richiedere a CSI (Sprint 0, ❌ Punti Aperti INT)~~ ✅ Non serve: il Notificatore di Deleghe è `notify-mb`, si riusa il client UNP di BATCH-02 (INT-10, 20/11/2026)

### Neutral
- Notificatore UNP resta disponibile per altre notifiche applicative

## Alternatives considered

| Alternativa | Motivo scarto |
|---|---|
| Notificatore UNP (canale unico generico) | Errato per natura dell'atto: rilascio consenso è atto formale, non notifica generica |
| Notifica sincrona al cittadino al click "Salva" | Risk race condition: cittadino confermato ma BATCH-01 in errore → divergenza percepita |
| Notifica indipendente (fire-and-forget al click) | Stesso problema |

## Open issues

- ~~INT-05: distinzione formalizzata in SRS — Notificatore di Deleghe ≠ Notificatore UNP~~ ✅ recepito. 🔄 27/10/2026: recepito in SRS ma **non chiuso**, da rivedere dopo INT-10: nel codice l'avviso al cittadino usa già `notify-mb`, lo stesso servizio di UNP ([[wiki/sources/2026-10-27-revisione-be-slide-domande\|2026-10-27-revisione-be-slide-domande]]). ✅ 20/11/2026: INT-10 chiuso, Notificatore di Deleghe = `notify-mb`. La distinzione recepita nell'SRS va tolta nell'allineamento SRS pendente.
- ~~Approvvigionamento spec/API Notificatore di Deleghe da CSI~~ ✅ **chiuso (call CSI 06/08/2026):** componente AS-IS legacy, riciclato — nessun nuovo sviluppo richiesto

## References

- [[wiki/concepts/sistemi-esterni-integrati\|Sistemi Esterni Integrati]] §Notificatore di Deleghe + §Notificatore UNP
- [[wiki/concepts/batch-processes\|Processi Batch — BATCH-01, BATCH-02, BATCH-03]] §Notifica al cittadino post-COMPLETATO
- [[wiki/analyses/analysis-2026-05-14-risposte-mf-srs-v3\|Risposte MF SRS v3]] MF33R31
- Correlato: [[wiki/docs/adr/ADR-007-batch-01-5min-skip-locked\|ADR-007-batch-01-5min-skip-locked]] BATCH-01 5min (precondizione `COMPLETATO`)
