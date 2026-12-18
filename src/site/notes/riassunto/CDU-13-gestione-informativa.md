---
{"dg-publish":true,"permalink":"/riassunto/cdu-13-gestione-informativa/","dg-note-properties":{}}
---

# CDU-13 — Gestione informativa (Back Office)

**Perimetro:** FE ✅ · BE ✅ — Riferimenti: SRS v10 §6.13, §7.2, §8.3.5, §8.3.6, §8.3.9, §8.4.5, §8.4.8; ADR-015, ADR-016 (superato da ADR-028), ADR-028; logica stati CSI 23/11/2026.

## Cosa fa

L'operatore carica e gestisce le **informative privacy** collegate ai consensi: testo HTML, PDF, date di validità, flag `online` (il flag `annulla_consensi` non serve più con la logica CSI del 23/11/2026).

Le informative sono **versionate**: per cambiare un'informativa se ne pubblica una nuova e si mette una data di scadenza alla precedente. La scadenza **non** aggiorna subito i consensi. Se ne occupa **BATCH-02** di notte: i consensi ATT legati all'informativa scaduta vengono annullati in automatico (ANN con valore NE) e l'annullamento è notificato alle aziende (logica CSI, 23/11/2026).

## Precondizioni

Operatore autenticato.

## Flusso

1. "Configurazione" → "Gestione Informative".
2. Selezione del sotto-tipo di consenso.
3. Inserimento della nuova informativa: descrizione, HTML, PDF opzionale, data decorrenza, data scadenza opzionale, flag.
4. Il sistema salva il PDF sullo storage e crea **una nuova versione** in `cons_d_informativa`.
5. Gli allegati (PDF, HTML) vanno in `cons_t_allegato` (`d_informativa_id`, `allegato_tipo_id` → `cons_d_allegato_tipo`).
6. Mettere una data di scadenza sulla precedente segnala a BATCH-02 che c'è da elaborare.

## Campi

| Campo | Obbl. | Formato / validazione | Default |
|---|---|---|---|
| sotto_tipo_consenso | sì | FK valida `cons_d_sotto_tipo_cons` ("Selezionare il tipo di consenso associato") | |
| desc_informativa | sì | testo ("Descrizione obbligatoria") | |
| html_informativa | sì | HTML ("Testo informativa obbligatorio") | |
| pdf_informativa | no | upload .pdf | |
| data_decorrenza | sì | GG/MM/AAAA | oggi |
| data_scadenza | no | > decorrenza ("Data scadenza non valida") | |
| online | no | checkbox | selezionato |

## Regole importanti

- **Versionamento, non modifica in place**: una nuova informativa è un nuovo record. L'informativa corrente di un sotto-tipo è quella con `data_decorrenza <= oggi`, `data_scadenza` nulla o futura, non cancellata, la più recente.
- La modifica dell'**allegato** non cambia lo stato dei consensi espressi.
- `online` è una **colonna nuova** su `cons_d_informativa` (non presente nel DB AS-IS), sorgente autoritativa del flag in V1.0.
  - ~~`online = false` vuol dire consenso esprimibile solo de visu, presso un punto assistito.~~ Indica il **canale**, non lo stato di pubblicazione: la pubblicazione dipende dalle date. In V1.0 il flag si salva sull'informativa ma non limita nessun canale: l'operatore è il punto assistito (BE-18) e il contratto della Webapp Cittadino non porta il flag, quindi il servizio accetta il consenso come oggi (15/12/2026).
  - `annulla_consensi` non serve più: con la logica CSI, al cambio di informativa l'annullamento è sempre automatico.
- Aziendale con informativa per azienda: relazione in `cons_r_informativa_asr` (BE-06, 09/10/2026).
  - È **generale** un'informativa senza righe in `cons_r_informativa_asr`.
  - Per un'azienda si cerca prima l'informativa corrente collegata a quell'azienda; se non c'è, vale la generale corrente dello stesso sotto-tipo.
  - Una nuova informativa dell'azienda chiude solo la precedente della stessa azienda; la generale resta valida.
  - Elenco delle aziende associabili all'informativa: tutte le aziende attive (ente non cancellato), anche senza endpoint (DEV-01, risposta CSI 10/12/2026). La regola «almeno un endpoint attivo» vale solo nella raccolta del consenso. Il FE (`notice-management.service.ts`, metodo `companies()`) prende l'elenco da `GET /api/v1/backoffice/enti`, lo stesso della gestione enti (CDU-14), già nel BFF; campi `codAsr`, `descAsr`, `tipoEnte`; con l'elenco vuoto risponde 200 con `[]`, non 204. Il Punto Assistito resta su `GET /informativa/get-asl-list/{cfOperatore}`, che filtra sugli endpoint attivi (14/12/2026).
- Allegati: PDF e HTML vanno entrambi in `cons_t_allegato`; l'HTML resta anche in `html_informativa`, che è il testo mostrato nel form. Stessa operazione, stesso contenuto (BE-07).

## Logica di backend

**ALG01 — Creazione/Modifica**
1. Validazione dei campi.
2. INSERT in `cons_d_informativa` (`sotto_tipo_consenso`, `tipo_consenso`, `desc_informativa`, `html_informativa`, date, `online`, `stato_elaborazione = 'DA_ELABORARE'`, `login_operazione`; `ruoloop_id` vuoto come nell'AS-IS).
3. PDF caricato: salvataggio sullo storage dedicato, percorso in `pdf_informativa` e record in `cons_t_allegato`.
4. Eventuale relazione con le ASR in `cons_r_informativa_asr`.
5. Audit `csi_log_audit`: operazione registrata come inserimento o modifica, secondo la linea guida CSI sui log (~~`GESTIONE_INFORMATIVA`~~, 15/12/2026).

**ALG02 — Scadenza: NON sincrona**
Quando si imposta `data_scadenza` sulla precedente, il servizio **non** aggiorna i consensi: un numero alto di record manderebbe in timeout la richiesta HTTP. Si limita a lasciare l'informativa marcata `DA_ELABORARE` (flag/messaggio per BATCH-02). Tutta la storicizzazione è in [BATCH-02](BATCH-02-scadenza-informativa.md).

## Riferimento AS-IS

Il contratto `Informativa` AS-IS (`id_informativa, desc_informativa, html_informativa, tipo_consenso, sotto_tipo_consenso, pdf_informativa, data_decorrenza, data_scadenza`) indica i campi già presenti.

## Come svilupparlo

**Backend**
- `GET /api/v1/backoffice/informative?sotto_tipo_consenso=...` (storico delle versioni), `GET /api/v1/backoffice/informative/{id}`, `POST /api/v1/backoffice/informative` (multipart per il PDF), `PATCH /api/v1/backoffice/informative/{id}` per impostare la scadenza. Modifica di una versione già in uso: vedi DEV-09 (deciso 02/12/2026: prima della decorrenza tutto modificabile, dopo solo `data_scadenza`).
- Servizio di storage del PDF su file system (DEV-11). Lo stesso file è servito da CDU-06.
- Validazione: date coerenti, nessuna sovrapposizione anomala tra versioni dello stesso sotto-tipo (regola da fissare).
- Migrazione: aggiungere `online` e `stato_elaborazione`. Per le informative esistenti (CPROL) `online = true`, il default della maschera (BE-08). `annulla_consensi` non serve più (logica CSI).

**Frontend**
- Selezione del sotto-tipo → elenco versioni (corrente, future, scadute).
- Form nuova versione con editor HTML, upload PDF, date e flag.
- Azione "imposta scadenza" sulla versione corrente, con avviso degli effetti (annullamento dei consensi collegati, notifica alle aziende con valore NE).
- Checkbox `annulla_consensi` da togliere dalla maschera (logica CSI, 23/11/2026).

## Dipendenze

CDU-12 (sotto-tipi); storage; a valle BATCH-02, CDU-06 e il Form Renderer.

## Punti aperti

- ~~Codice/versione dell'informativa~~ **Deciso 06/10/2026:** nessuna colonna `versione`. La versione è la riga stessa (`d_informativa_id`), ordinata per `data_decorrenza`; CDU-15 espone solo `informativa.id` e le date.
- ~~Storage dei PDF su IaaS → DEV-11~~ Chiuso il 18/11: PDF su file system; caricamento fino a 10 MB, oltre il limite errore nel formato standard (dev BE, 24/11/2026). `pdf_informativa`: indirizzo web per le informative migrate, file system per le nuove (dev BE, 24/11/2026). Per il cittadino valgono gli indirizzi web pubblici (sito fsepiemonte.it): per le informative nuove li pubblica CSI e li registra sul database. L'indirizzo va nello stesso campo `pdf_informativa`, al posto del percorso: finché CSI non lo sostituisce, al cittadino arriva il percorso sul server, che dal portale non si apre; CSI lo registra prima della data di decorrenza. Con più server la cartella dei PDF è condivisa tra tutti (dev, 18/12/2026). La maschera CDU-13 non cambia (15/12/2026). CSI scrive l'indirizzo web anche in `html_informativa`, che il form dell'operatore mostra come testo: per le informative nuove l'operatore vede l'indirizzo al posto del testo, come già per le migrate. Il PDF si scarica anche con l'indirizzo (nessuno sviluppo, dev BE 15/12/2026).
- Correzione di una versione già pubblicata (es. refuso) → **DEV-09** chiuso il 02/12/2026: prima della decorrenza tutto modificabile; in vigore solo `data_scadenza` (il testo accettato dal cittadino non può cambiare); un errore si corregge con una nuova versione.
- Prima informativa propria di un'azienda che usava la generale → **DEV-10** chiuso il 23/11/2026: CSI risponde che non è possibile uno scambio tra tipologie di consenso; la generale resta valida e i consensi già espressi non scadono.
- ~~Rapporto con i flag Online/Annulla della maschera CDU-12~~ **Chiuso 22/10/2026:** la maschera CDU-12 non li ha più (SRS rev. 1.19).
- «Informativa generale» e «Aziende associate» si escludono: con la generale spuntata l'elenco aziende va disabilitato (rifinitura FE N-01, ancora parziale nel mockup rev. 12).
- ~~Associazione di aziende a un'informativa già pubblicata: il mockup non la prevede; il vincolo e l'eventuale associazione prima della decorrenza vanno concordati con il BE (R-01).~~ **Deciso 02/12/2026 (DEV-09):** le aziende associate si modificano solo prima della decorrenza.
