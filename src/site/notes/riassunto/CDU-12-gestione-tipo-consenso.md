---
{"dg-publish":true,"permalink":"/riassunto/cdu-12-gestione-tipo-consenso/","dg-note-properties":{}}
---

# CDU-12 — Gestione tipo consenso (Back Office)

**Perimetro:** FE ✅ · BE ✅ — Riferimenti: SRS v10 §6.12 (rev. 1.19), §8.3.2-8.3.4, §8.3.23-25, §8.4.5, §8.4.6; requisiti [1] par. 2.2.2.1; ADR-008, ADR-023.

## Cosa fa

È la funzione di configurazione che **definisce i consensi**. L'operatore crea o modifica un tipo/sotto-tipo di consenso: codice, descrizione, validità, valori possibili, testi del form e aziende a cui si applica.

Tutto quello che il **Form Renderer** (CDU-09/10/11) mostra viene da qui. CDU-12 è quindi l'hub che popola le tabelle di configurazione.

## Precondizioni

Operatore autenticato sul PUA con il profilo di configurazione (call CSI 28/10/2026).

## Flusso

1. "Gestione Tipo Consenso" → elenco consensi con filtri per **Codice** e **Tipo** (Nazionale, Regionale, Aziendale).
2. "Nuovo Tipo Consenso" → maschera in tre sezioni: **Dati Generali**, **Parametri Aggiuntivi**, **Associazione Enti**.
3. Compilazione dei dati generali e dei parametri.
4. Scelta del tipo (Nazionale/Regionale/Aziendale): la lista enti si popola dinamicamente (ALG01).
5. Selezione di uno o più enti.
6. Salva → validazione → salvataggio di tutte le entità (ALG02) → messaggio e lista aggiornata.

**Variante modifica**: maschera precompilata. Sono modificabili **solo** Descrizione, Data fine e associazione enti. Codice, tipo, data inizio, valori ammessi e parametri restano in sola lettura (mockup FE rev. 12, pag. 17-18).

**Solo creazione e modifica** (15/12/2026): niente eliminazione di un consenso e niente tipologie oltre Nazionale, Regionale e Aziendale; se il codice le ha, si tolgono. Non si toglie nemmeno un singolo endpoint da un consenso: il consenso è legato all'azienda, non agli endpoint (14/12/2026), e un endpoint si chiude da CDU-14.

**Chiusura di un consenso** (15/12/2026, nessuno sviluppo): la data di fine chiude solo i legami del consenso con le aziende. Per chiudere anche l'informativa e i consensi espressi, come chiede il requisito V03, l'operatore mette all'informativa in vigore, in CDU-13, la stessa data di scadenza. L'annullamento dei consensi e l'avviso al cittadino li fa BATCH-02, come per ogni informativa scaduta.

## Campi

| Sezione | Campo | Obbl. | Formato / validazione |
|---|---|---|---|
| Dati generali | Codice Consenso | sì | max 20, la lunghezza della colonna sul DB (~~max 50~~, dev BE 15/12/2026); univoco in `cons_d_sotto_tipo_cons` ("Codice consenso già esistente") |
| | Descrizione | sì | max 255 |
| | Data inizio decorrenza | sì | GG/MM/AAAA, default oggi |
| | Data fine decorrenza | no | > inizio ("Data fine non valida") |
| | Valori possibili | sì | multi-select, almeno uno ("Selezionare almeno un valore") |
| | fk_tipo_cons | sì | FK valida verso `cons_d_tipo_cons` |
| Parametri aggiuntivi | Descrizione estesa | sì | text area |
| | Domanda da porre | sì | max 255 (è l'etichetta del radio nel form) |
| | Testo aggiuntivo | no | text area |
| Associazione enti | Tipo consenso | sì | Nazionale / Regionale / Aziendale |
| | Enti/Aziende | sì | multi-select, almeno uno ("Associare almeno un ente") |

## Dove si salvano i flag `online` e `annulla_consensi` (importante)

In V1.0 i due flag **non** vanno in `cons_r_consenso_parametro`. La loro unica sorgente autoritativa è **`cons_d_informativa`**: deroga al requisito V03 approvata da CSI il 20/07/2026 (GOV-02). È la stessa sorgente letta da BATCH-02.

Le due colonne **non esistono nel DB AS-IS**: vanno create con gli script di migrazione TO-BE. In caso di conflitto tra tipo consenso e informativa prevale l'informativa.

Conseguenza: i due flag **non compaiono nella maschera CDU-12**. Si impostano solo sull'informativa, in [CDU-13](CDU-13-gestione-informativa.md) (SRS rev. 1.19 del 22/10/2026, punto A-03 della verifica mockup).

> ⚠️ **Logica stati CSI (23/11/2026):** il flag `annulla_consensi` non serve più (al cambio di informativa l'annullamento è automatico). Resta solo `online`, su `cons_d_informativa`.

## Logica di backend

**ALG01 — Popolamento enti per tipo**

| Tipo | Query |
|---|---|
| Nazionale | `cons_d_asr` con `tipo_ente = 'NAZIONALE'` |
| Regionale | `tipo_ente = 'REGIONALE'` |
| Aziendale | `tipo_ente = 'AZIENDALE'`, ente attivo (`data_cancellazione` vuota, validità in corso). ~~**e** almeno un record attivo in `cons_r_asr_endpoint`~~ tolto il 10/12/2026: in configurazione l'endpoint non è richiesto (DEV-01, risposta CSI) |

La regola «almeno un endpoint attivo» resta solo nella raccolta del consenso (CDU-08, CDU-09, servizi del cittadino). Il criterio «ente attivo» vale per tutti e tre i tipi: è una decisione Exprivia del 10/12/2026. Il salvataggio accetta solo enti attivi della tipologia del consenso, come l'elenco di ALG01 (dev BE, 15/12/2026). Sul DB DEV la 999 non ha ancora `tipo_ente = 'REGIONALE'`: la imposta CSI (DEV-07). Finché manca, la 999 non si associa ai consensi regionali.

`cons_d_asr.tipo_ente` è una **colonna nuova** (decisione interna del 24/09/2026): va creata e valorizzata in migrazione per gli enti esistenti.

**ALG02 — Salvataggio** (transazione unica)
1. INSERT `cons_d_sotto_tipo_cons` (codice, descrizione, date, `tipo_consenso` FK).
2. Per ogni parametro (Descrizione estesa, Domanda, Testo): INSERT in `cons_r_consenso_parametro` (`sotto_tipo_consenso`, `param_id` ricavato da `cons_d_parametro` per codice, `param_val`). Online e Annulla non si salvano qui (vedi sopra).
3. Per ogni valore possibile: INSERT in `cons_r_consenso_valore` (`sotto_tipo_consenso`, `valore_consenso` FK `cons_d_valore_cons`, validità).
4. Per ogni ente: INSERT nel legame consenso-azienda, salvato a parte dagli endpoint (14/12/2026). Si può associare anche un'azienda senza endpoint; prima il sistema dava errore. **Logica regionale**: se tipo Regionale ed ente regionale (la 999 con `tipo_ente = 'REGIONALE'`, descrizione «Regione Piemonte»; un nuovo ente regionale segue la stessa logica), il sistema crea N record, uno per **ogni ASR** della regione, con o senza endpoint (DEV-07, 02/12/2026).
5. Audit in `csi_log_audit`.

Modifica: in linea con la storicizzazione delle tabelle di relazione (`validita_fine`/`valida_fine`, `data_cancellazione`) conviene chiudere e riaprire le righe invece di cancellarle.

## Come svilupparlo

**Backend**
- CRUD `/api/v1/backoffice/tipi-consenso` (lista filtrata, dettaglio, create, update limitato ai campi ammessi).
- Lookup: tipi consenso (`cons_d_tipo_cons`), valori (`cons_d_valore_cons`), parametri (`cons_d_parametro`), enti per tipo (ALG01).
- Prerequisito DB: seed di `cons_d_parametro` con le chiavi (DESCRIZIONE_ESTESA, DOMANDA, TESTO_AGGIUNTIVO; codici da fissare) e di `tipo_ente` sugli enti esistenti.

**Frontend**
- Lista con filtri; maschera a tre sezioni; select del tipo che ricarica la multi-select degli enti; in modifica solo i campi ammessi abilitati.

## Dipendenze

Colonne/tabelle nuove in migrazione (`tipo_ente`, `cons_r_consenso_valore`, `cons_r_consenso_parametro`, `cons_d_parametro`). È a monte di CDU-09/10/11 e di CDU-13.

## Punti aperti

- ~~Rapporto tra i flag Online/Annulla nella maschera CDU-12 e i flag sull'informativa (CDU-13)~~ **Chiuso 22/10/2026:** i flag stanno solo in CDU-13 (SRS rev. 1.19).
- Codici di `cons_d_parametro`. ~~Formato (testo o HTML) di Descrizione estesa / Testo aggiuntivo~~ deciso 02/12/2026: HTML ripulito dal FE.
- ~~Colonna d'ordine per i valori ammessi.~~ Deciso 02/12/2026: nessuna colonna, ordine fisso dal catalogo `cons_d_valore_cons` (SI, poi NO).
- ~~Elenco ASR della "Regione Piemonte" per la logica regionale: con quale criterio? Tutte le `tipo_ente = 'AZIENDALE'`?~~ **Deciso 10/12/2026 (decisione Exprivia, da DEV-01):** tutte le aziende attive (`tipo_ente = 'AZIENDALE'`, ente non cancellato), con o senza endpoint.
