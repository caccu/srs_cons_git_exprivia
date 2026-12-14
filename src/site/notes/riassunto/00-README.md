---
{"dg-publish":true,"permalink":"/riassunto/00-readme/","dg-note-properties":{}}
---

# Riassunto tecnico-funzionale dei CDU — Gestione Consensi (CONSPREF)

Aggiornato al 01/12/2026. Fonte principale: `CONSPREF-SRS-V1.0-revised_v10.md` (rev. 1.29), integrata con ADR-001÷028 (ADR-026 form dinamico, accepted il 23/11; ADR-027 architettura senza API Manager; ADR-028 macchina a stati CSI V01), risposte CSI del 23/11 e del 27/11 e risposte al dev BE del 30/11/2026, documentazione del Configuratore SOLCONFIG (18/11/2026), risposte al dev BE del 22/10/2026 (BE-09÷BE-20), verifica del mockup FE rev. 12, riscontro CSI del 25/09/2026, ricognizione endpoint AS-IS del 22/09/2026 e risposta al team FE sul Form Renderer del 01/10/2026.

Lo scopo di questa cartella è pratico: leggendo un file si deve capire **cosa fa il caso d'uso** e **come va sviluppato**. Per il dettaglio normativo resta valido l'SRS: qui ogni file rimanda ai paragrafi di riferimento.

---

## 1. Il sistema in due righe

Gestione Consensi è il sistema regionale (Regione Piemonte, gestito da CSI) che raccoglie e conserva i consensi sanitari degli assistiti: nazionali (es. FSE), regionali (es. presa in carico cronicità) e aziendali (es. Ritiro On Line referti di una singola ASR). Ogni variazione viene storicizzata e notificata ai Sistemi Informativi Aziendali (SIA) delle ASR.

Il progetto è un **rifacimento**: stesso dominio, nuovo stack (Angular 21 + Spring Boot 3.4.10+ / Java 17 + PostgreSQL 18 su IaaS Nivola), nuove funzioni di configurazione e nuove API verso i SIA.

## 2. Perimetro di sviluppo (ADR-021, precisato 22/09/2026 e 25/09/2026)

- **Si sviluppa un solo frontend: la Webapp Operatore**, a cui si accede dal PUA con due profili di Back Office: operatore di sportello (CDU-06÷11) e profilo di configurazione (CDU-12÷14), come chiarito nella call CSI del 28/10/2026.
- La **Webapp Cittadino** esiste già, è separata e non si tocca. Il **backend però è unico**: va rifatto anche per i servizi che usa la Webapp Cittadino, senza cambiarne il contratto (iso-funzionalità).
- Gestione Deleghe è **fuori perimetro**: il backend non la chiama, riceve solo il CF del delegato (`cf_delegato`) e lo registra.
- GASP Salute (SPID/CIE del cittadino) è fuori perimetro e **non arriva al backend**: l'autenticazione si chiude su SANSOL/APISAN. La Webapp Cittadino chiama il backend sul SOAP `ConsensoBeService`, da esporre a contratto invariato (ADR-025).

### Mappa dei CDU

| CDU | Nome | FE (Webapp Operatore) | BE | File |
|---|---|---|---|---|
| CDU-01a | Accesso operatore da PUA | ✅ | ✅ | [CDU-01a](CDU-01a-accesso-operatore.md) |
| CDU-01b, 02, 03, 04 | Area Cittadino | ❌ | ✅ iso-funzionalità | [BE Cittadino](BE-cittadino-CDU-01b-02-03-04.md) |
| CDU-05 | Modifica valore (operatore) | coincide con CDU-11 | ✅ | [CDU-05/11](CDU-05-CDU-11-modifica-valore.md) |
| CDU-06 | Scarico informativa | ✅ (solo lato operatore, da CDU-08) | ✅ unico servizio per Op. e Citt. | [CDU-06](CDU-06-scarico-informativa.md) |
| CDU-07 | Ricerca assistito (AURA) | ✅ | ✅ | [CDU-07](CDU-07-ricerca-assistito.md) |
| CDU-08 | Consultazione consensi assistito | ✅ | ✅ | [CDU-08](CDU-08-consultazione-consensi.md) |
| CDU-09 | Rilascio consenso per conto | ✅ | ✅ | [CDU-09](CDU-09-rilascio-consenso.md) |
| CDU-10 | Modifica consenso per conto | ✅ | ✅ | [CDU-10](CDU-10-modifica-consenso.md) |
| CDU-11 | Modifica valore per conto | ✅ | ✅ | [CDU-05/11](CDU-05-CDU-11-modifica-valore.md) |
| CDU-12 | Gestione tipo consenso | ✅ (Back Office) | ✅ | [CDU-12](CDU-12-gestione-tipo-consenso.md) |
| CDU-13 | Gestione informativa | ✅ (Back Office) | ✅ | [CDU-13](CDU-13-gestione-informativa.md) |
| CDU-14 | Gestione enti ed endpoint | ✅ (Back Office) | ✅ (snapshot e manutenzione fuori V1.0, 27/11) | [CDU-14](CDU-14-gestione-ente-endpoint.md) |
| CDU-15 | API stato consenso per SIA | — | ✅ | [CDU-15](CDU-15-api-stato-consenso.md) |
| CDU-16 | API configurazione per SIA | — | ✅ | [CDU-16](CDU-16-api-configurazione.md) |
| CDU-17 | Snapshot PULL per allineamento | ⛔ fuori V1.0 (27/11) | ⛔ fuori V1.0: allineamento fuori linea a cura delle ASR | [CDU-17](CDU-17-snapshot-pull.md) |
| BATCH-01 | Notifica consensi alle aziende | — | ✅ | [BATCH-01](BATCH-01-notifica-consensi.md) |
| BATCH-02 | Scadenza/annullamento informativa | — | ✅ | [BATCH-02](BATCH-02-scadenza-informativa.md) |
| §7.4 | Manutenzione endpoint ASR (start/stop) | ⛔ fuori V1.0 (27/11) | ⛔ fuori V1.0, con CDU-17 (BE-25 pending) | [Manutenzione](MANUTENZIONE-endpoint-asr.md) |
| BATCH-03 | Allineamento push | **rimosso**, sostituito da CDU-17 | — | — |

**Lista FE Operatore da stimare:** 01a, 06, 07, 08, 09, 10, 11, 12, 13, 14 (CDU-05 lato operatore è la stessa maschera di CDU-11).

## 3. Componenti trasversali

Prima dei singoli CDU conviene leggere [TRASV-componenti-comuni.md](TRASV-componenti-comuni.md). Contiene i pezzi riusati da più casi d'uso:

- motore di **storicizzazione** del consenso (mai UPDATE in place);
- **coda di notifica** `cons_t_notifica` alimentata dai CDU e svuotata da BATCH-01;
- **audit** (`csi_log_audit`) e **tracciatura servizi esterni** (`cons_t_traccia_serv_est`);
- sicurezza: sessione PUA per la webapp e chiave condivisa tra BFF e backend, che passa solo il CF dell'operatore **dopo il login** (al login passa anche token e `ipBrowser` per LCCE, INT-09) (ente = endpoint scelto, nessun filtro sull'ente per l'operatore); in V1.0 nessun REST esposto ai SIA, CDU-17 e manutenzione solo dall'operatore di configurazione (rotte `/internal/v1/backoffice/...`, proposta A+D, ST-11); `ConsprefService` con firma WS-Security come oggi; niente API Manager;
- client SOAP (Apache CXF) verso AURA e SIA; servizi SOAP in ingresso da mantenere: `/services/ConsprefService` (aziende federate, LIS) e `ConsensoBeService` (Webapp Cittadino, ADR-025);
- errori RFC 7807;
- **Form Renderer** dinamico per CDU-09/10/11;
- colonne nuove da creare in migrazione.

## 4. Ordine di sviluppo consigliato

L'ordine segue le dipendenze reali tra i pezzi.

1. **Fondamenta**: schema DB TO-BE e script di migrazione (colonne nuove: `online` e `stato_elaborazione` su `cons_d_informativa`, mentre `annulla_consensi` non serve più con la logica stati CSI del 23/11/2026; `tipo_ente` su `cons_d_asr`; `stato_allineamento` su `cons_r_asr_endpoint` (fuori V1.0 dal 27/11); tabelle nuove come `cons_r_consenso_valore` popolata SI/NO, `cons_t_traccia_serv_est`, `cons_t_batch_errori`, `cons_d_asr_destinazione`; legame consenso-azienda salvato a parte dagli endpoint, anche per le aziende senza endpoint, nome della tabella dal BE, modifica da segnalare a CSI, 14/12/2026), audit, gestione errori, sicurezza PUA.
2. **CDU-01a** (accesso) e **CDU-07** (ricerca AURA): senza questi non si entra nella webapp.
3. **CDU-08** (elenco consensi) e **CDU-06** (scarico informativa).
4. **Motore di storicizzazione + coda notifiche**, poi **CDU-11/05** (il più semplice dei tre form), quindi **CDU-09** e **CDU-10** sul Form Renderer.
5. **BATCH-01** (consuma la coda creata al punto 4).
6. **Back Office**: CDU-12 → CDU-13 → CDU-14 (CDU-12 popola le tabelle che il Form Renderer legge).
7. **BATCH-02** (scatta dalle informative gestite in CDU-13).
8. **Allineamento e manutenzione**: ⛔ fuori dal flusso di sviluppo V1.0 (risposte CSI del 27/11/2026): il pregresso di un nuovo endpoint lo migrano le ASR fuori linea, CSI fa un export se serve. Resta la gestione del nuovo endpoint da CDU-14; ~~OpenAPI dei servizi degli endpoint (PULL-09)~~ non serve più (02/12/2026). I REST di CDU-15/16 per i SIA restano nel codice, non esposti.
9. **Backend area Cittadino** a iso-funzionalità, in parallelo: SOAP `ConsensoBeService` con lo stesso WSDL (ADR-025).

## 5. Punti aperti trasversali (da tenere d'occhio)

| Punto | Impatto | Stato |
|---|---|---|
| Contratto Webapp Cittadino = SOAP `ConsensoBeService` via APISAN (ADR-025, 10 operazioni, 9 usate da SANSOL) | Non regressione del BE Cittadino | Solo conferma CSI (INT-06/INT-08) |
| DEV-04: codici HTTP 502/409/503 per errori esterni/DB | Contratto errori FE e integrazioni | Chiuso 03/12/2026: stessi casi su REST e SOAP |
| ~~DEV-05: BE raggiungibile solo dal Gateway APIMBBONE~~ | Sicurezza CDU-15/16/17 | Superato da ADR-027 (nessun API Manager) |
| ST-11: CDU-17 e manutenzione in V1.0 solo dall'operatore, con CSV identico all'AS-IS (proposta A+D; vincolo: nessun lavoro per le ASR) | Sicurezza SIA | ✅ Chiuso 27/11/2026: CSI non vuole lo snapshot, allineamento fuori linea; manutenzione fuori V1.0; domande sui certificati chiuse il 02/12/2026 (si replica il vecchio sistema; certificati di produzione a cura di CSI). ~~Mutual TLS (decisione dedotta)~~: `ConsprefService` usa la firma WS-Security (verifica sul codice del 06/11/2026) |
| DEV-01: `modifyToRevoked` AS-IS e regola di esclusione aziende con endpoint dismessi (ASR 904 da ripristinare) | CDU-08/09/12/13/14, elenco ASR | ✅ Chiuso 10/12/2026 (risposta CSI): raccolta solo con almeno un endpoint attivo (BE-16); in configurazione (CDU-12, CDU-13) elenco di tutte le aziende e gli enti attivi, anche senza endpoint |
| Valore effettivo di `fonte_id` per il Punto Assistito (`PASS` etichetta logica, es. `WA_PASS` nel DB AS-IS). Nel contratto SOAP (documento CPROL v02c): tipo fonte `PASS`, codice fonte `WA_PASS` | CDU-09/10/11 | ✅ Chiuso 24/11/2026: `WA_PASS`, già usato (BE-01) |
| INT-10: Notificatore di Deleghe = `notify-mb` | avviso al cittadino dopo `COMPLETATO` (BATCH-01) | ✅ Chiuso 20/11/2026: sì, stesso servizio (collega Exprivia) |
| Regole residue del Form Renderer: ~~domande multiple~~ (una sola domanda per sotto-tipo, FE-08, 23/11/2026), ~~default del radio~~ (nessuna preselezione, 11/12/2026), ~~HTML nei parametri~~ (HTML ripulito dal FE, 02/12/2026). Chiuse: `online = NO` lato operatore (BE-18); una azienda per operazione (FE-03, deciso 02/12/2026 senza verifica AS-IS) | CDU-09/10/11 | ✅ Chiuso 11/12/2026 (decisioni Exprivia) |
| Stato `IN_MANUTENZIONE` e modello dati start/stop | Manutenzione endpoint | Chiuso (02/11/2026, SRS rev. 1.29): colonna `cons_t_endpoint.stato_endpoint` (`ATTIVO`, `IN_MANUTENZIONE`), separata da `stato_allineamento`; ripresa con `stato = ATTIVO`. In V1.0 la manutenzione la imposta e la toglie l'operatore da CDU-14, su richiesta dell'azienda (proposta A+D, BE-25 e BE-25b). ⏸ 27/11/2026: manutenzione fuori dal flusso di sviluppo V1.0, BE-25 e BE-25b pending. |
| Infrastruttura IaaS: ingress/TLS, segreti, scaling | Deploy | Aperto con CSI |
