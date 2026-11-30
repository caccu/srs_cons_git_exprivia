---
{"dg-publish":true,"permalink":"/wiki/sources/2026-11-30-risposte-dev-be-stati-endpoint/","title":"Risposte al dev BE su stati, contatti endpoint e notifiche (30/11/2026)","tags":["dev-be","macchina-a-stati","att","sca","ann","srv-03","srv-04","cdu-14","st-19","notifiche","decisioni-exprivia"],"dg-note-properties":{"title":"Risposte al dev BE su stati, contatti endpoint e notifiche (30/11/2026)","aliases":["Risposte al dev BE su stati, contatti endpoint e notifiche (30/11/2026)"],"type":"source","tags":["dev-be","macchina-a-stati","att","sca","ann","srv-03","srv-04","cdu-14","st-19","notifiche","decisioni-exprivia"],"created":"2026-11-30","updated":"2026-11-30","sources":["2026-11-30-risposte-dev-be-stati-endpoint"],"related":["[[ciclo-vita-consenso|Ciclo di vita del consenso]]","[[2026-11-23-passaggi-stato-consenso-csi|Passaggi di stato del consenso — logica CSI V01]]","[[2026-11-27-risposte-csi-riscontro-stati-cdu17|Risposte CSI al riscontro sui passaggi di stato e su CDU-17 (27/11/2026)]]","[[analysis-2026-05-14-punti-aperti-csi|Punti aperti CSI]]"]}}
---


# Risposte al dev BE su stati, contatti endpoint e notifiche (30/11/2026)

**Fonte:** domande del dev BE (Henri Molla, [[wiki/entities/exprivia\|Exprivia]]) incollate dall'utente il 30/11/2026, dopo l'adeguamento del backend alle [[wiki/sources/2026-11-27-risposte-csi-riscontro-stati-cdu17\|risposte CSI del 27/11]] (stati ATT, SCA e ANN con valori SI, NO e NE; niente snapshot né manutenzione degli endpoint). Le risposte sono decisioni Exprivia approvate dall'utente lo stesso giorno, con il criterio della soluzione più semplice. Le affermazioni sul codice sono dichiarazioni del dev.

## Domande e decisioni

1. **Passaggio da SI a NO verso le aziende.** Il dev oggi lo invia come acquisizione con valore NO; il vecchio sistema lo inviava come revoca. Lo [[wiki/sources/2026-11-23-passaggi-stato-consenso-csi\|schema V01]] non indica il messaggio.
   - **Decisione:** da SI a NO si invia la revoca (SRV-04), come nel vecchio sistema: le aziende non devono adeguare niente, ed è coerente con l'annullamento, già inviato con SRV-04.
   - Primo NO su un consenso mai espresso: acquisizione (SRV-03) con valore NO, come oggi.
   - Da NO a SI: acquisizione (SRV-03) con valore SI.
   - Nel DB vale lo schema V01: il record precedente passa a SCA con il suo valore e nasce un nuovo ATT. Cambia solo il messaggio verso le aziende.
2. **Consenso annullato e poi espresso di nuovo.** Il dev oggi chiude il record annullato come SCA.
   - **Decisione:** il record resta **ANN/NE**, riceve solo la data di fine, e nasce il nuovo ATT. Nello schema V01 SCA ha sempre valore SI o NO: la combinazione SCA/NE non esiste. Così lo storico mostra l'annullamento.
   - Il consenso in vigore resta quello con la data di fine vuota. Le query che cercano gli annullati in vigore devono filtrare anche sulla data di fine vuota, non solo su stato = ANN.
   - Lo schema V01 non descrive questo caso; non serve chiedere prima a CSI, perché si resta nelle combinazioni previste. Da citare come precisazione nel prossimo riscontro.
3. **Tabella dei contatti per endpoint (ST-19).**
   - **Decisione:** da 0 a N contatti per endpoint, solo e-mail, usati in V1.0 solo per l'avviso «endpoint aggiunto».
   - La tabella sostituisce `notifica_email` dell'endpoint: il valore attuale si migra nella tabella e il campo si toglie.
   - Struttura minima: id, id endpoint, e-mail. I contenuti li carica CSI; in V1.0 nessuna maschera di gestione in CDU-14.
4. **Testo dell'avviso «endpoint aggiunto».** Oggi: «È stato registrato un nuovo endpoint di notifica (id X) per l'ASR Y.»
   - **Decisione:** resta così. Il recupero del pregresso a carico dell'azienda è già il comportamento AS-IS, confermato da CSI il 27/11.
5. **Vista delle notifiche nella webapp operatore.**
   - **Decisione:** non serve in V1.0; non è prevista da nessun caso d'uso.

## Impatto sulla wiki

- [[wiki/concepts/ciclo-vita-consenso\|ciclo-vita-consenso]]: messaggi verso le aziende per sì → no, primo no e no → sì; riespressione dopo l'annullamento.
- [[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|analysis-2026-05-14-punti-aperti-csi]]: ST-19.
