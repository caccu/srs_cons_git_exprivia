---
{"dg-publish":true,"permalink":"/wiki/sources/2026-12-10-risposta-csi-dev-01/","title":"Risposta CSI su DEV-01 — aziende senza endpoint attivi (10/12/2026)","tags":["csi-piemonte","risposta-csi","endpoint","cdu-08","cdu-09","cdu-12","cdu-13"],"dg-note-properties":{"title":"Risposta CSI su DEV-01 — aziende senza endpoint attivi (10/12/2026)","type":"source","tags":["csi-piemonte","risposta-csi","endpoint","cdu-08","cdu-09","cdu-12","cdu-13"],"created":"2026-12-10","updated":"2026-12-14","sources":[],"related":["[[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|Punti Aperti CSI]]","[[wiki/concepts/gestione-consensi-applicativo\|gestione-consensi-applicativo]]"]}}
---


# Risposta CSI su DEV-01 — aziende senza endpoint attivi

**Data:** 10/12/2026. **Canale:** mail di CSI in risposta alla domanda DEV-01 del 03/12/2026 (`presentazione/Mail_CSI_DEV-01_03_12_2026.md`), l'ultima domanda aperta verso CSI.

## Domanda

Il nuovo sistema propone un'azienda, sia per raccogliere un consenso sia per associarla a un consenso in configurazione, solo se ha almeno un endpoint attivo. Il 05/11 CSI aveva detto che gli endpoint sono opzionali. Opzioni proposte: a) almeno un endpoint attivo (comportamento attuale); b) basta l'ente attivo.

## Testo della risposta

> Per chiarimento specifichiamo la differenza fra visibilità fra cittadino / operatore punto assistito e operatore di backoffice che configura consenso / informativa:
> - La regola che vale nei CDU che coinvolgono cittadini / punti assistito (raccolta consenso) è la seguente il consenso si raccoglie soltanto se c'è un endpoint attivo.
> - La regola che vale nei CDU che coinvolgono operatore di backoffice che configura consenso / informativa è la seguente non è vincolante che ci sia un endpoint per visualizzare nell'elenco le aziende /enti a cui associare il consenso

## Cosa cambia

- **Raccolta** (Webapp Cittadino, Punto Assistito: CDU-08, CDU-09 e servizi del cittadino): l'azienda si propone solo con almeno un endpoint attivo. È il comportamento già sviluppato (BE-16), nessuna modifica.
- **Configurazione da back office** (CDU-12 associazione enti, CDU-13 aziende dell'informativa): l'elenco mostra tutte le aziende e gli enti attivi, anche senza endpoint. Nel codice va tolta da ALG01 di CDU-12 la condizione «almeno un record attivo in `cons_r_asr_endpoint`»; da verificare se CDU-13 applica lo stesso filtro. 🆕 14/12/2026: verificato dal dev BE, filtrava (la pagina delle informative usava l'elenco del Punto Assistito); corretto nel FE con `GET /api/v1/backoffice/enti`.

## Decisioni Exprivia sui casi non coperti

- «Ente attivo» in configurazione: ente non cancellato (`data_cancellazione` vuota, validità in corso).
- Consenso regionale: invariata la regola 2 della specifica del form (un record per ogni azienda collegata, anche senza endpoint); la notifica parte solo verso gli endpoint attivi.

## Pagine aggiornate

- [[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|Punti Aperti CSI]]: DEV-01 e BE-16 chiusi; nessuna domanda aperta verso CSI.
- [[wiki/concepts/gestione-consensi-applicativo\|gestione-consensi-applicativo]]: regola dell'elenco ASR (raccolta e configurazione).
- [[wiki/overview\|overview]]: voce del 10/12/2026.
- Riassunti (`riassunto/`): 00-README, CDU-08, CDU-12 (ALG01), CDU-13, CDU-14.
