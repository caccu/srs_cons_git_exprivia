---
{"dg-publish":true,"permalink":"/riassunto/cdu-08-consultazione-consensi/","dg-note-properties":{}}
---

# CDU-08 — Consultazione dei consensi di un assistito

**Perimetro:** FE ✅ · BE ✅ — Riferimenti: SRS v10 §6.8 (rinvia a §6.2 CDU-02), §6.3 ALG01, §7.4; riscontro CSI 25/09/2026 (DEV-01); logica stati CSI 23/11/2026.

## Cosa fa

È il **cruscotto dell'assistito** lato operatore: mostra lo stato di tutti i suoi consensi. Da qui partono le azioni: rilascio (CDU-09), modifica (CDU-10), cambio valore (CDU-11), scarico dell'informativa (CDU-06).

## Precondizioni

Operatore autenticato; assistito selezionato in CDU-07.

## Cosa mostra

La logica è identica al CDU-02 del cittadino. Per ogni consenso:
- nome del consenso (`desc_sotto_tipo_cons`);
- ente/ASR di riferimento (per gli aziendali);
- stato e valore (logica CSI 23/11/2026): ATT/SI «Acconsento», ATT/NO «Nego»; ANN e mai espresso «non espresso»;
- valore espresso;
- data di acquisizione / ultima modifica;
- informativa associata.

Raggruppamento per tipologia (Nazionali, Regionali, Aziendali) o per stato. Il clic su una riga apre il dettaglio.

Regole di presentazione (dal CDU-03 ALG01 e dal passo 2):
- **regionale**: una riga con lo stato globale;
- **aziendale**: una riga **per ogni azienda**, con il suo stato;
- vanno mostrati anche i consensi **non ancora espressi** o **ANNULLATI**, perché da qui si avvia il rilascio;
- consenso con informativa `online = false`: ~~per il cittadino è "non esprimibile online".~~ non limita il cittadino, perché il contratto della Webapp Cittadino non porta il flag (15/12/2026). Per l'operatore **non è un blocco**: è lui il Punto Assistito (BE-18, 22/10/2026).

Azioni per riga, abilitate in base allo stato:

| Stato | Azioni |
|---|---|
| non espresso / ANN | Rilascia (CDU-09); per ANN anche Modifica (CDU-10, resta separato, 27/11) |
| ATT (SI o NO) | **Cambia valore** (CDU-11), Scarica informativa (CDU-06) |
| ~~endpoint in allineamento (`IN_CORSO`) o in manutenzione (`IN_MANUTENZIONE`, stato dell'endpoint, §7.4)~~ fuori V1.0 (27/11) | ~~rilascio, modifica e cambio valore disabilitati, con messaggio di indisponibilità~~; consultazione e PDF sempre disponibili |

Variante: nessun consenso espresso → messaggio informativo e invito al rilascio.

## Riferimento AS-IS

`GET /informativa/find/{cf}/{cfOperatore}` restituisce l'elenco delle informative, ognuna con `consenso_list[]` per ASR; `GET /informativa/get-asl-list/{cfOperatore}` restituisce l'elenco ASR; `GET /informativa/get-sotto-tipo-services{cf}` i sotto-tipi. Nel TO-BE il FE si adegua al nuovo BE (DEV-01). Il contratto AS-IS resta come riferimento di comportamento.

Due comportamenti AS-IS da **non** replicare così come sono:
- l'esclusione hard-coded dell'**ASR 904 (San Luigi)** decade: va ripristinata;
- l'esclusione delle aziende va legata allo **stato degli endpoint** dell'azienda (endpoint dismessi), non a codici scritti nel codice.

## Come svilupparlo

**Backend**
- Endpoint, ad esempio `GET /consensi/{cfAssistito}` (CF operatore dalla sessione). Restituisce per ogni sotto-tipo configurato e valido (`cons_d_sotto_tipo_cons`) e per ogni ASR pertinente:
  - il record corrente in `cons_t_consenso` (`data_fine IS NULL`) oppure "non espresso" (nessun record oppure stato ANN);
  - `tipo_stato`, `valore_consenso`, `data_acquisizione`, `d_informativa_id` + descrizione;
  - lo stato dell'endpoint dell'azienda (`stato_allineamento`, manutenzione). Per la manutenzione il BE usa `aziendaInManutenzione` e `statoEndpoint`, aggiunti anche al servizio legacy `informativa/find` da cui il FE costruisce la lista (righe da concordare tra BE e FE, 02/11/2026). ⛔ Allineamento e manutenzione fuori V1.0 dal 27/11.
- Le **azioni** le ricava il FE solo dallo stato del consenso (~~flag `online` e stato dell'endpoint~~: il flag non blocca l'operatore dal 22/10 né il cittadino dal 15/12, la manutenzione è fuori V1.0; dev BE, 18/12/2026): un calcolo lato BE non è requisito di SRS né wiki (BE-20, 22/10/2026). Non va confuso con `valori_ammessi`, che è requisito (ADR-023).
- Elenco ASR: da `cons_d_asr` e `cons_r_sotto_tipo_cons_asr_endpoint` / `cons_r_asr_endpoint`, escludendo le aziende senza endpoint validi: azienda mostrata solo se ha almeno un endpoint attivo (BE-16, confermata da CSI il 10/12/2026, DEV-01).
- Audit della consultazione in `csi_log_audit` (operazione su dati sanitari dell'assistito).

**Frontend**
- Pagina cruscotto con intestazione assistito (dati da CDU-07), gruppi per tipologia, righe per azienda, badge di stato, pulsanti azione abilitati dal BE.
- Dettaglio consenso (pannello o pagina).
- Punto d'ingresso per CDU-06, 09, 10, 11.

## Dipendenze

CDU-07; dati configurati da CDU-12/13/14 (sotto-tipi, informative, enti, endpoint).

## Punti aperti

- ~~Regola esatta di esclusione delle "aziende con endpoint dismessi": basta un endpoint dismesso o devono esserlo tutti? Vale solo per l'elenco o anche per la raccolta?~~ **Chiuso 10/12/2026 (DEV-01, risposta CSI):** nella raccolta l'azienda si propone solo con almeno un endpoint attivo. Il controllo è solo negli elenchi: il salvataggio non verifica gli endpoint, come nel vecchio sistema, così un consenso già espresso resta variabile e revocabile anche se l'azienda perde gli endpoint (decisione Exprivia 14/12/2026). La regola non vale per la configurazione da back office (CDU-12, CDU-13).
- ~~`modifyToRevoked` AS-IS senza risposta CSI: chiedere di nuovo o chiudere con decisione interna.~~ **Chiuso 27/10/2026 (decisione interna):** non si riporta, i nuovi servizi creano il NO in un passo.
- ~~Comportamento per l'operatore dei consensi con `online = false`~~ **Chiuso 22/10/2026 (BE-18):** l'operatore può rilasciarli e modificarli; ~~il flag limita solo il canale cittadino (SRS §8.4.5).~~ in V1.0 il flag non limita nemmeno il canale cittadino (15/12/2026).
