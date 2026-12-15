---
{"dg-publish":true,"permalink":"/wiki/sources/2026-12-15-risposte-domande-chiusura-henri/","title":"Risposte alle domande di chiusura del dev BE (15/12/2026)","tags":["dev-be","chiusura","cittadino","notifiche","cdu-06","cdu-12","cdu-13","cdu-14","cdu-16","batch-01","batch-02"],"dg-note-properties":{"title":"Risposte alle domande di chiusura del dev BE (15/12/2026)","type":"source","tags":["dev-be","chiusura","cittadino","notifiche","cdu-06","cdu-12","cdu-13","cdu-14","cdu-16","batch-01","batch-02"],"created":"2026-12-15","updated":"2026-12-15","sources":[],"related":["[[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|Punti Aperti CSI]]","[[wiki/docs/adr/ADR-012-notificatore-deleghe-post-completato\|ADR-012]]","[[wiki/concepts/batch-processes\|batch-processes]]","[[wiki/entities/notificatore-unp\|notificatore-unp]]"]}}
---


# Risposte alle domande di chiusura del dev BE

**Data:** 15/12/2026. **Canale:** mail del dev BE (Henri) con le domande ancora aperte dal 09/12 e alcune nuove, verificate prima sulla wiki del 14/12, sui requisiti CSI V03, sulle linee guida CSI e sul vecchio sistema; risposta di Exprivia inviata lo stesso giorno.

**Criterio:** chiudere il progetto senza sviluppi nuovi. Dove il sistema funziona già, resta com'è.

**Seguito dello stesso giorno:** il dev BE ha corretto `pdf_url` e verificato i punti 1, 3 e 7; le risposte sotto sono aggiornate.

## Risposte

1. **Regionale consultato con l'azienda:** contratto invariato. Verifica del dev BE: con 999 oggi i regionali registrati sulle aziende collegate rispondono «Non esistono occorrenze». Deciso un piccolo sviluppo: con 999 il servizio cerca il regionale su qualunque azienda collegata e lo restituisce una sola volta, mostrato come 999, come prima.
2. **Informativa non online:** resta com'è, il servizio del cittadino accetta il consenso. Il contratto non porta il flag, quindi in V1.0 `online` non limita il canale del cittadino (supera la regola CDU-03 e BE-18 sul cittadino).
3. **PDF e testo delle informative nuove:** come oggi. PDF e testo per il cittadino li pubblica CSI sul sito fsepiemonte.it e il servizio passa gli indirizzi web, come per le migrate. Per le informative nuove gli indirizzi li registra CSI sul database; CDU-13 non cambia. Chiude il punto aperto di CDU-06. CSI scrive l'indirizzo anche nel campo del testo, che il form dell'operatore mostra: per le informative nuove l'operatore vede l'indirizzo al posto del testo, come per le migrate (nessuno sviluppo).
4. **Gestione tipo consenso:** solo creazione e modifica; niente eliminazione né tipologie oltre Nazionale, Regionale e Aziendale.
5. **Audit delle informative:** operazione registrata come inserimento o modifica, secondo la linea guida CSI sui log.
6. **Conservazione di audit e tracce:** in V1.0 nessuna pulizia, come nel vecchio sistema; il periodo lo concorda CSI con il cliente.
7. **Avviso di conferma per un regionale:** resta com'è, un avviso per ogni record consegnato; i record dello stesso cittadino pronti nello stesso giro del batch danno un solo avviso, quindi più avvisi arrivano solo se le aziende ricevono in giri diversi.
8. **Tag verso il notificatore:** si mantiene quello del vecchio sistema, senza domanda a CSI (il 03/12 CSI ha chiesto di mantenere logica e template).
9. **Chiusura di un consenso (CDU-12):** nessuno sviluppo. L'operatore mette la data di fine al consenso e la stessa data di scadenza all'informativa in vigore (CDU-13); l'annullamento e l'avviso li fa BATCH-02.
10. **Togliere un solo endpoint (CDU-12):** non serve; il consenso è legato all'azienda, un endpoint si chiude da CDU-14.
11. **Avviso di annullamento per un regionale (BATCH-02):** resta com'è, un avviso per ogni record annullato.
12. **Avviso al delegato:** solo al cittadino, come il requisito V03 e il vecchio sistema.
13. **Messaggio al notificatore:** resta com'è oggi, senza domande a CSI.
14. **Configurazione dell'ente (CDU-16):** servizio non esposto in V1.0 (ADR-027), nessun intervento.

## Allineamenti segnalati dal dev BE (comportamento del codice)

- Specifica del form: `html_informativa`, `has_pdf`, `pdf_url` (indirizzo web del PDF solo per le migrate; per le nuove è vuoto e il FE usa il servizio di scarico); blocchi sempre false (versione 0.9).
- CDU-12: codice consenso al massimo 20 caratteri; salvataggio solo con enti attivi della tipologia del consenso; la 999 come REGIONALE la imposta CSI (DEV-07).
- CDU-14: oggetto dell'avviso «Nuovo endpoint registrato», solo dopo un salvataggio riuscito; rotte per le aziende tolte dal codice il 30/11/2026.
- BE-28 fatto il 03/12/2026.
- Pagina del Notificatore UNP: UNP e Notificatore di Deleghe sono lo stesso servizio (INT-10).

## Pagine aggiornate

[[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|Punti Aperti CSI]] (BE-18, BE-28), [[wiki/docs/adr/ADR-012-notificatore-deleghe-post-completato\|ADR-012]], [[wiki/entities/notificatore-unp\|notificatore-unp]], [[wiki/concepts/batch-processes\|batch-processes]], [[wiki/concepts/gestione-consensi-applicativo\|gestione-consensi-applicativo]], [[wiki/concepts/sistemi-esterni-integrati\|sistemi-esterni-integrati]]; riassunti BE cittadino, CDU-06, CDU-08, CDU-09, CDU-12, CDU-13, CDU-14, CDU-16, BATCH-01, BATCH-02, TRASV, manutenzione; specifica del form 0.9.
