---
{"dg-publish":true,"permalink":"/wiki/sources/2026-12-18-commenti-csi-deck-v3/","title":"Commenti CSI sul deck tecnico V3 e risposte Exprivia (18/12/2026)","tags":["csi","deck","glossario","telemed","notificatore","profili","int-06","int-07","int-09","bat-02","adr-025","adr-027"],"dg-note-properties":{"title":"Commenti CSI sul deck tecnico V3 e risposte Exprivia (18/12/2026)","type":"source","tags":["csi","deck","glossario","telemed","notificatore","profili","int-06","int-07","int-09","bat-02","adr-025","adr-027"],"created":"2026-12-18","updated":"2026-12-18","sources":[],"related":["[[analysis-2026-05-14-punti-aperti-csi|Punti Aperti CSI]]","[[wiki/docs/adr/ADR-012-notificatore-deleghe-post-completato\|ADR-012]]","[[wiki/docs/adr/ADR-028-macchina-stati-csi\|ADR-028]]","[[wiki/entities/notificatore-unp\|notificatore-unp]]","[[wiki/concepts/batch-processes\|batch-processes]]"]}}
---


# Commenti CSI sul deck tecnico V3 e risposte Exprivia (18/12/2026)

**Fonte:** `wiki/raw/CONSPREF-presentazione-tecnica_2026-10-28_glossario_V3_REVCSI.pptx`, 28 commenti di CSI (Gaia Bourlot) sulle slide di glossario 43, 44, 45, 46, 47, 49, 50, 51, 52, 54 e 62. Il deck rivisto è precedente alla soluzione di DEV-01 (10/12/2026).

**Risposte:** `presentazione/Risposte_CSI_commenti_deck_V3_2026-12-18.docx` (sorgente `.md` nella stessa cartella), scritte sulla wiki senza sviluppi nuovi.

## Cosa cambia per il progetto

- **DEV-08:** TELEMED non esiste in produzione. Non si migra e non ci sono collegamenti da aggiungere; la pulizia del dato è a cura di CSI ([[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|tracker]]).
- **DEV-07:** pulizia e adeguamento dei dati sulla 999 a cura di CSI, come già deciso.
- **ID-02:** il ruolo è sempre OAM (operatore amministrativo) e cambia solo il profilo (es. utente X, ruolo OAM, profilo operatore gestione consensi). Il ruolo OGC non serve. CSI crea i profili e comunica i codici. Il backend legge i profili da LCCE; a riservare CDU-12÷14 al profilo dedicato è il BFF della Webapp Operatore (dev, 18/12/2026).
- **INT-10:** il «Notificatore di Deleghe» non esiste: il servizio è il Notificatore cittadini (`notify-mb`), che invia notifiche a tutti i servizi online (SoL). Codice invariato ([[wiki/entities/notificatore-unp\|notificatore-unp]], [[wiki/docs/adr/ADR-012-notificatore-deleghe-post-completato\|ADR-012]]).
- **INT-06/08 e INT-07:** confermati da CSI, chiusi.
- **BAT-01:** nei test usare consensi creati apposta, non i consensi CPROL.
- **DEV-01, INF-05, BE-24, ST-16:** confermati o «OK», nessun impatto.

## Domande di chiarimento e risposte date

- **ADR-007** (fermo servizio con invio ogni 5 minuti): verifica SRV-05 a ogni giro, mail di errore ai contatti dell'endpoint, notifiche in coda fino al giro successivo, 3 tentativi poi errore permanente. La mail va ai contatti dell'endpoint (le aziende, non CSI) e riparte a ogni giro finché l'endpoint non risponde. Per acquisizioni e revoche parte quando la chiamata fallisce, non se l'azienda risponde con esito negativo, come nel vecchio sistema (dev, 18/12/2026) ([[wiki/concepts/batch-processes\|batch-processes]], BE-27, EXP-06).
- **ADR-010** (stessa logica per il cittadino): backend unico, stessi componenti comuni, stati, consenso regionale ed errori; restano le differenze del vecchio sistema tra i due canali (ST-17, ADR-025).
- **ADR-018** (errori SOAP): i servizi SOAP mantengono formato e codici di oggi, con gli stessi casi del back office (DEV-04); esempio ERR_0019.
- **ADR-025** (differenze): stesso WSDL; cambiano i dati: stati e NE ([[wiki/docs/adr/ADR-028-macchina-stati-csi\|ADR-028]]), regionale per azienda, errori, indirizzi web delle informative, flag online non usato, tracciatura.
- **ADR-026** (migrazione dei campi nuovi): tre colonne nuove popolate dagli script di migrazione con le tre voci di oggi; colonne da riportare nel piano di migrazione (CONSPREF-DMP).
- **ADR-027** (chiave condivisa): segreto tra BFF e backend, 401 senza chiave, valore configurato negli ambienti come segreto applicativo (INF-05).
- **DEV-02** (tracciatura): CF dell'assistito e CF dell'operatore in `login_operazione`; nel canale cittadino CF del delegato in `cf_delegato`.
- **DEV-11** (PDF): file system con percorso configurabile per le informative nuove; l'operatore scarica dal servizio di scarico; il cittadino riceve gli indirizzi web su fsepiemonte.it. Percorso e indirizzo stanno nello stesso campo `pdf_informativa`: finché CSI non registra l'indirizzo, al cittadino arriva il percorso sul server, che non si apre; CSI lo registra prima della data di decorrenza. Con più server la cartella dei PDF è condivisa (dev, 18/12/2026).
- **INT-09** (sessione sul bilanciatore): sessione HTTP del BFF sul server del login; chiesta a CSI la sessione sticky sul bilanciatore della Webapp Operatore.
- **BAT-02** (soluzione): superata da [[wiki/docs/adr/ADR-028-macchina-stati-csi\|ADR-028]]: alla scadenza dell'informativa BATCH-02 annulla i consensi collegati sullo stesso record (ANN/NE, senza data di fine; prima copia del record ATT nello storico), con SRV-04 alle aziende e avviso UNP al cittadino.
- **BE-18** (informativa de visu mai registrata sul portale): nessun impatto, il flag online in V1.0 non limita nessun canale.
- **CDU-15 e CDU-16** (non esposti ma in perimetro?): sviluppati e nel codice, non esposti in V1.0; per esporli serve un nuovo ADR.
