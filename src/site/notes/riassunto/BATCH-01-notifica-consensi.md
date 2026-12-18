---
{"dg-publish":true,"permalink":"/riassunto/batch-01-notifica-consensi/","dg-note-properties":{}}
---

# BATCH-01 — Notifica consensi verso aziende/enti

**Perimetro:** BE ✅ — Riferimenti: SRS v10 §7.1, §8.3.13, §8.3.14, §8.4.2, §8.4.9; ADR-007, ADR-012, ADR-014; Specifica WebService ConsensoRegionaleAziendale v03.

## Cosa fa

Svuota la **coda delle notifiche** (`cons_t_notifica`) e invia ai SIA delle ASR, via **SOAP**, ogni nuovo consenso o variazione. I record in coda li scrivono i CDU di salvataggio (09/10/11 e BE cittadino) e BATCH-02 (annullamenti).

Quando tutte le notifiche di un record di consenso risultano consegnate (`COMPLETATO`), avvisa il cittadino tramite il **Notificatore di Deleghe**, che è `notify-mb`, la stessa API del client UNP di BATCH-02 (**INT-10** chiuso il 20/11/2026). Un avviso per ogni record, come il codice di oggi; i record dello stesso cittadino pronti nello stesso giro del batch danno un solo avviso. Più avvisi arrivano solo se le aziende ricevono in giri diversi. Solo al cittadino, non al delegato, come il requisito V03 e il vecchio sistema (~~tutte le notifiche di una variazione; cittadino/delegato~~, 15/12/2026).

## Dati di base

- Nome: `NotificaConsensi`. Periodicità: **ogni 5 minuti** (AS-IS: 30).
- Input: `cons_t_notifica` con `not_stato = 'DA_INVIARE'`. Output: chiamate SOAP e aggiornamento della coda.

## Logica

1. **Selezione con lock** (ALG01), sicura con più istanze in parallelo:
   ```sql
   SELECT * FROM cons_t_notifica
   WHERE not_stato = 'DA_INVIARE' AND data_cancellazione IS NULL
   ORDER BY data_creazione
   LIMIT :batch_size
   FOR UPDATE SKIP LOCKED;
   ```
2. Per ogni record: costruzione del messaggio SOAP. **SRV-03 `NotificaAcquisizioneConsenso`** per il primo no e per i passaggi da no a sì (e ogni prima espressione), **SRV-04 `NotificaRevocaConsenso`** per i passaggi da sì a no e per gli annullamenti (decisioni Exprivia del 27/11 e del 30/11, ADR-028). Campi obbligatori: `codFiscale`, `codAsr`, `codConsenso`, `valConsenso` (SI/NO; NE per l'annullamento), `dataAcquisizione`, `codOperatore`, `fonte`. I nomi esatti vanno presi dal WSDL.
3. Invio a `not_endp_url`.
4. Esito OK → stato inviato/completato e `not_fine`.
5. Errore HTTP o SOAP Fault (VAR01) → `not_stato = 'ERRORE'`, dettaglio in `cons_t_notifica_errore_dett`, `num_tentativi + 1`. Dopo **3 tentativi** (`MAX_TENTATIVI` configurabile) → **`ERRORE_PERMANENTE`**: non viene più ripreso in automatico e richiede intervento manuale. Il ritentativo avviene a ogni ciclo del batch (5 minuti, senza backoff) per le notifiche in `ERRORE` con `num_tentativi < MAX_TENTATIVI` (decisione Exprivia 30/10/2026 su BE-26, confermata il 02/12/2026 senza chiedere a CSI; già nel codice, dev BE 24/11/2026); le notifiche non tentate per manutenzione non contano. Se in un ciclo un endpoint non risponde (errore di connessione o timeout), le altre notifiche verso quell'endpoint si saltano fino al ciclo successivo senza consumare tentativi; gli errori funzionali restituiti dal sistema dell'azienda contano (SRS rev. 1.28, decisione 02/11/2026). ~~Un consenso `ANNULLATO` si invia sempre come revoca (SRV-04, NO), qualunque fosse il valore precedente.~~ Regola respinta da CSI il 23/11/2026: con la logica CSI un consenso annullato si invia con valore NE; operazione SRV-04 (decisione Exprivia del 27/11); accettazione di NE da parte delle aziende a carico di CSI. Il riporto a `DA_INVIARE` è una procedura manuale. Con una notifica in `ERRORE_PERMANENTE` l'avviso al cittadino resta fermo.
   - 🆕 03/12/2026 (CSI): invio in ordine verso ogni endpoint (EXP-06); mail di errore mantenute, destinatari da `cons_t_endpoint_contatto` (BE-27); modalità test con servizio finto (BE-28).
   - 🆕 03/12/2026 (dev BE, decisione Exprivia): al primo invio non riuscito verso un endpoint, di qualunque tipo, il batch si ferma su quell'endpoint e al giro dopo riparte dalla stessa notifica (come il vecchio batch). Dopo l'errore permanente le notifiche successive ripartono; quella in errore permanente si riprende a mano solo se non è stata superata da una notifica più recente sullo stesso consenso. Mail di errore anche per le revoche. Ripresa con una procedura documentata per CSI (elenco delle notifiche non superate e rimessa in coda). Superata = esiste una notifica più recente, in qualunque stato, verso lo stesso endpoint, per lo stesso cittadino, sottotipo di consenso e azienda.
   - 🆕 04/12/2026 (decisione Exprivia): a ogni giro, prima degli invii, una chiamata di verifica SRV-05 per endpoint, come il vecchio batch. Se non riesce, in quel giro nessun invio a quell'endpoint e mail ai suoi contatti.
   - 🆕 18/12/2026 (dev): la mail di errore va ai contatti dell'endpoint, cioè alle aziende, non a CSI, salvo indirizzi CSI tra i contatti; con l'endpoint fermo riparte a ogni giro (ogni 5 minuti). Per acquisizioni e revoche parte quando la chiamata fallisce, non se l'azienda risponde con esito negativo, come nel vecchio sistema.
6. Tutte le notifiche di un record COMPLETATE → invio della conferma al cittadino via Notificatore di Deleghe (mai prima); un avviso per record, uno solo per i record dello stesso cittadino pronti nello stesso giro (15/12/2026).
7. Ogni chiamata tracciata in `cons_t_traccia_serv_est`. Eccezioni non fatali in `cons_t_batch_errori`.

Macchina a stati indicativa (ADR-007): `DA_INVIARE → IN_INVIO → INVIATO | ERRORE → (retry) IN_INVIO | ERRORE_PERMANENTE`.

~~Durante una **manutenzione ASR** (§7.4) le notifiche verso quell'azienda sono sospese: i record restano in coda.~~ ⛔ Manutenzione fuori V1.0 dal 27/11.

I record con `flag_notifica_cittadino = TRUE` **non** li gestisce BATCH-01: li invia BATCH-02 all'UNP.

## Come svilupparlo

- Job schedulato (Spring `@Scheduled` o Spring Batch) con transazioni brevi per lotto.
- Client **Apache CXF** generato dal WSDL v03 (contratto SIA **invariato**, nessuna migrazione a REST).
- Configurazione: `batch_size`, `MAX_TENTATIVI`, timeout SOAP, autenticazione verso i SIA come da contratto AS-IS.
- Funzione di "conferma COMPLETATO per variazione": raggruppare i record di `cons_t_notifica` per `cons_id` (o UUID della variazione) e verificare che siano tutti consegnati.
- Migrazione: colonne `num_tentativi`, `flag_notifica_cittadino`, `notificatore_uuid`, `notificatore_data_invio`; tabella `cons_t_batch_errori`.
- Test: concorrenza tra due istanze (nessun doppio invio), retry, errore permanente, sospensione per manutenzione (non in V1.0).
- I due batch sono spenti per default: negli ambienti di deploy si accendono con la loro variabile d'ambiente (dev BE, 24/11/2026).

## Punti aperti

- ~~Conferma CSI dell'operazione WSDL corretta~~ **Chiuso (BAT-01, call CSI 20/07/2026):** SRV-03 e SRV-04 confermati.
- Notificatore di Deleghe (**INT-10**): nel legacy l'avviso al cittadino lo invia `consprefnotifica` su `notify-mb` (`/api/v1/topics/messages`, token nell'header `x-authentication`), la stessa API del client UNP di BATCH-02. Sono lo stesso servizio (INT-10 chiuso il 20/11/2026): si riusa quel client. Messaggio e tag (`r_piemon,sanita,consensi,comunicazioni`) restano come oggi: template email del vecchio sistema (richiesta CSI del 03/12), sezione per l'app IO e identificativo come nel codice attuale, senza domande a CSI (15/12/2026).
- ~~Definizione di "variazione COMPLETATA" per i consensi regionali (N record × M endpoint).~~ **Chiuso 15/12/2026:** avviso per singolo record, come il codice di oggi; uno solo per i record dello stesso cittadino pronti nello stesso giro.
- ~~Strumento di rilancio manuale degli `ERRORE_PERMANENTE` (funzione di Back Office o operazione DB?).~~ **Chiuso 03/12/2026:** procedura documentata per CSI, nessuna funzione dell'operatore.
