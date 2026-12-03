---
{"dg-publish":true,"permalink":"/wiki/docs/adr/readme/","title":"Architecture Decision Records — Gestione Consensi","dg-note-properties":{"title":"Architecture Decision Records — Gestione Consensi","type":"index","created":"2026-05-19","updated":"2026-12-01"}}
---


# Architecture Decision Records — Indice

Registry delle decisioni architetturali del progetto **Gestione Consensi Regione Piemonte**. Ogni ADR cattura una decisione che chiude opzioni concrete, con conseguenze tecniche durature. Formato: Nygard-style con frontmatter YAML per machine-readability.

**Convenzioni:**
- Numerazione sequenziale `ADR-NNN` (zero-padded a 3 cifre)
- Status: `proposed` → `accepted` → (`deprecated` | `superseded by [ADR-MMM]`)
- ADR non si modificano post `accepted` — si aggiunge un nuovo ADR che supersede
- Cross-link wiki: ogni ADR linka concept/analysis pages in `wiki/` rilevanti; viceversa le pages elencano gli ADR pertinenti

---

## Registry

| # | Titolo | Status | Data | Tema |
|---|---|---|---|---|
| [ADR-001](ADR-001-stack-tecnologico.md) | Stack tecnologico (Spring Boot 3 + Java 17 + Angular 21 + PG18) | accepted | 2026-03-02 | Stack |
| [ADR-002](ADR-002-piattaforma-ecaas.md) | Piattaforma ECaaS Kubernetes Nivola + vincoli | superseded | 2026-03-02 | Infrastruttura |
| [ADR-003](ADR-003-dbaas-nivola.md) | DBaaS Nivola esterno al namespace | accepted | 2026-03-02 | Infrastruttura |
| [ADR-004](ADR-004-no-api-gateway.md) | No API Gateway — sicurezza applicativa via Spring Security | superseded by ADR-027 | 2026-03-02 | Sicurezza |
| [ADR-005](ADR-005-sicurezza-cdu-15-16.md) | Sicurezza CDU-15/16 — OAuth2 CC + JWT + autorizzazione per ente | superseded by ADR-027 | 2026-05-14 | Sicurezza |
| [ADR-006](ADR-006-batch-03-pull-cdu-17.md) | Sostituzione BATCH-03 push → CDU-17 PULL (centro stella) | **accepted** (snapshot CDU-17 fuori perimetro V1.0, 27/11/2026) | 2026-07-20 | Batch / Integrazione |
| [ADR-007](ADR-007-batch-01-5min-skip-locked.md) | BATCH-01 5 min con SKIP LOCKED | accepted | 2026-05-14 | Batch |
| [ADR-008](ADR-008-ssot-form-renderer.md) | SSoT Form Renderer unico (Cittadino + Operatore) — nota scope: solo Op | accepted | 2026-05-14 | UX / Architettura |
| [ADR-009](ADR-009-eliminazione-sistemats.md) | Eliminazione SistemaTS dall'integrazione | accepted | 2026-05-14 | Integrazione |
| [ADR-010](ADR-010-cdu-01-split.md) | Split CDU-01 in CDU-01a Operatore + CDU-01b Cittadino — nota scope: solo 01a | accepted | 2026-05-14 | CDU |
| [ADR-011](ADR-011-merge-cdu-04-05-cittadino.md) | Merge CDU-04/CDU-05 lato Cittadino — pulsante unico | superseded | 2026-05-14 | UX / CDU |
| [ADR-012](ADR-012-notificatore-deleghe-post-completato.md) | Notifica via Notificatore di Deleghe (non UNP), post-COMPLETATO | accepted | 2026-05-14 | Notifica |
| [ADR-013](ADR-013-migrazione-pg-dump-restore.md) | Migrazione PG9 → PG18 via dump/restore | accepted | 2026-03-02 | Database / Migrazione |
| [ADR-014](ADR-014-apache-cxf-soap-client.md) | Apache CXF come client SOAP | accepted | 2026-03-02 | Integrazione |
| [ADR-015](ADR-015-storicizzazione-immutabile.md) | Storicizzazione immutabile (no sovrascrittura) | accepted (eccezione per l'annullamento, 27/11/2026) | 2026-03-02 | Modello dati |
| [ADR-016](ADR-016-scaduto-async-batch-02.md) | Stato SCADUTO async via BATCH-02 | superseded by ADR-028 | 2026-03-02 | Batch / Semantica |
| [ADR-017](ADR-017-lis-terzo-canale.md) | LIS terzo canale acquisizione consenso | superseded | 2026-05-14 | Canali |
| [ADR-018](ADR-018-rfc-7807-error-response.md) | RFC 7807 error response | accepted | 2026-03-02 | API |
| [ADR-019](ADR-019-cdu-06-pdf-scope-ridotto.md) | CDU-06 PDF — scope ridotto, no firma | superseded | 2026-05-14 | CDU |
| [ADR-020](ADR-020-lis-integrazione-be-esistente.md) | LIS/RIS — integrazione BE esistente, non terzo canale | accepted | 2026-08-06 | Integrazione |
| [ADR-021](ADR-021-perimetro-solo-operatore.md) | Perimetro progetto ridotto a Webapp Operatore — **solo FE; BE unico in perimetro** (prec. 22/09/2026) | accepted | 2026-08-06 | Perimetro |
| [ADR-022](ADR-022-cdu-06-scarico-informativa-operatore.md) | CDU-06 — scarico informativa anche per l'Operatore (FE Operatore) | accepted | 2026-09-25 | UX / CDU |
| [ADR-023](ADR-023-cdu-11-contratto-rest-valori-ammessi.md) | CDU-11 — contratto REST dedicato e valori ammessi da configurazione | accepted | 2026-09-29 | API |
| [ADR-024](ADR-024-cdu-14-destinazione-endpoint.md) | CDU-14 — valori del campo Destinazione degli endpoint (NOTIFICA_CONSENSO, WEBHOOK_ALLINEAMENTO) | accepted | 2026-10-15 | Modello dati |
| [ADR-025](ADR-025-contratto-cittadino-soap-consensobeservice.md) | Contratto Webapp Cittadino — SOAP `ConsensoBeService` preservato (via APISAN) | accepted | 2026-10-21 | Integrazioni |
| [ADR-026](ADR-026-form-dinamico-catalogo-campi.md) | Form dinamico: catalogo di campi tipizzati (`TESTO`, `TEXTAREA`, `DOMANDA`) (FE-08); rivisto il 16/11/2026: in V1.0 CDU-12 invariato, `ordine` e `obbligatorio` valorizzati dal BE, lista configurabile come evoluzione futura; confermato da CSI il 23/11/2026 | accepted | 2026-10-29 | UX / Modello dati |
| [ADR-027](ADR-027-architettura-senza-api-manager.md) | Architettura TO-BE senza API Manager: chiave condivisa BFF-backend, il BFF passa solo il CF dell'operatore (12/11/2026), basic APISAN, `ConsprefService` con firma WS-Security come oggi; CDU-15/16 non esposti; snapshot CDU-17 e manutenzione fuori dal flusso di sviluppo V1.0 (risposte CSI 27/11/2026) | accepted | 2026-11-05 | Sicurezza / Architettura |
| [ADR-028](ADR-028-macchina-stati-csi.md) | Macchina a stati TO-BE del consenso — logica CSI V01 (ATT/SCA/ANN, valori SI/NO/NE); annullamento sullo stesso record; SRV-03/SRV-04 verso le aziende | accepted | 2026-11-27 | Batch / Semantica |

---

## Stato decisioni per categoria

| Categoria | Accepted | Proposed | Deprecated/Superseded |
|---|---|---|---|
| Stack | 1 | 0 | 0 |
| Infrastruttura | 1 | 0 | 1 |
| Sicurezza | 1 | 0 | 2 |
| Batch | 3 | 0 | 1 |
| Integrazione | 4 | 0 | 0 |
| Modello dati | 3 | 0 | 0 |
| UX / CDU | 4 | 0 | 2 |
| API | 2 | 0 | 0 |
| Notifica | 1 | 0 | 0 |
| Canali | 0 | 0 | 1 |
| Perimetro | 1 | 0 | 0 |
| **Totale** | **21** | **0** | **7** |

ADR-006 (CDU-17 PULL) è stato **confermato dal committente nella call CSI del 20/07/2026** (rifacimento completo del caso d'uso) e portato a `accepted`. ADR-017 (LIS terzo canale) è stato **superato dalla call CSI del 06/08/2026** → [ADR-020](ADR-020-lis-integrazione-be-esistente.md). ADR-011 e ADR-019 (funzionalità cittadino) sono stati **superati dalla call CSI del 06/08/2026** → [ADR-021](ADR-021-perimetro-solo-operatore.md) (perimetro ridotto a Webapp Operatore). ADR-022 (25/09/2026) riprende lo scope funzionale di ADR-019 e lo estende all'Operatore, su risposta CSI. ~~Resta in stato `proposed` solo ADR-026 (form dinamico), in attesa della conferma CSI sul modello dati.~~ ADR-026 è `accepted` dal 23/11/2026: nessun ADR in stato `proposed`. ADR-016 (SCADUTO via BATCH-02) è superato da [ADR-028](ADR-028-macchina-stati-csi.md), logica di stati CSI confermata il 27/11/2026.

---

## Decision-graph (dipendenze concettuali)

```
ADR-001 stack
  ├── ADR-002 ECaaS
  │     └── ADR-003 DBaaS Nivola
  │           └── ADR-013 migrazione PG9 → PG18
  ├── ADR-014 Apache CXF
  └── ADR-007 BATCH-01 5min (SKIP LOCKED nativo PG18)

ADR-027 architettura senza API Manager (05/11/2026)
  ├── supersede ADR-004 no API GW
  └── supersede ADR-005 sicurezza CDU-15/16
        └── ADR-006 CDU-17 PULL (riusa pattern)

ADR-008 SSoT Form Renderer (nota scope: solo Operatore)
  ├── ADR-011 merge CDU-04/05 cittadino (pulsante unico) — superseded
  ├── ADR-023 CDU-11 contratto REST + valori ammessi da configurazione
  └── ADR-026 form dinamico: catalogo di campi tipizzati (FE-08, accepted 23/11/2026)

ADR-017 LIS terzo canale (superseded)
  └── ADR-020 LIS/RIS integrazione BE esistente (non riusa Form Renderer)

ADR-021 perimetro solo Operatore
  ├── supersede ADR-011 (merge CDU-04/05 cittadino)
  ├── supersede ADR-019 (CDU-06 PDF cittadino)
  └── ADR-022 CDU-06 scarico informativa anche Operatore (eccezione FE, riprende scope ADR-019)

ADR-015 storicizzazione immutabile
  ├── ADR-016 SCADUTO async via BATCH-02 — superseded
  └── ADR-028 macchina a stati CSI V01 (supersede ADR-016; eccezione ad ADR-015 per l'annullamento)

ADR-018 RFC 7807
  └── ADR-005 + ADR-006 (errori applicativi)

ADR-010 split CDU-01 (nota scope: solo 01a Operatore)
  └── ADR-009 no SistemaTS (CDU-07 a valle CDU-01a)

ADR-012 Notificatore Deleghe post-COMPLETATO
  └── ADR-007 BATCH-01 (precondizione COMPLETATO)

ADR-006 CDU-17 PULL + ADR-007 BATCH-01
  └── ADR-024 destinazione endpoint (NOTIFICA_CONSENSO per BATCH-01, WEBHOOK_ALLINEAMENTO per CDU-17)

ADR-019 CDU-06 PDF scope ridotto (standalone, allineato con UX cittadino) — superseded
```

---

## Punti aperti correlati

Vedi tracker autoritativo: [[wiki/analyses/analysis-2026-05-14-punti-aperti-csi\|analysis-2026-05-14-punti-aperti-csi]].

ADR con open issues:
- ~~**ADR-005**: SEC-01÷06~~ → superati da ADR-027 (nessun API Manager). **ADR-027**: chi chiama CDU-17; manutenzione da CDU-14 (domanda 12). ⛔ 27/11/2026: snapshot CDU-17 e manutenzione fuori dal flusso di sviluppo V1.0
- **ADR-006**: ✅ PULL-01 (blocco), PULL-02 (email+webhook), PULL-05/06/08 chiusi (call 20/07/2026); residui non bloccanti PULL-03/04/07 + swagger CDU-17. ⛔ 27/11/2026: snapshot CDU-17 e manutenzione fuori dal flusso di sviluppo V1.0
- **ADR-007**: ~~BAT-01 (WSDL SRV-01 vs SRV-03)~~ ✅ chiuso 20/07/2026; ritentativi nel codice (24/11/2026); ~~resta la conferma di CSI (EXP-06)~~ confermati da CSI il 03/12/2026, con invio in ordine verso ogni endpoint
- **ADR-010**: ~~ID-01 (GASP Salute protocollo)~~ non più bloccante — **frontend** CDU-01b fuori scope (ADR-021, 06/08/2026). ✅ Nessuna integrazione GASP nel backend: autenticazione chiusa su SANSOL/APISAN (dev BE 21/10/2026, ADR-025)
- **ADR-013**: ~~GOV-03 (responsabile CSI migrazione)~~ ✅ chiuso 16/07/2026 (CSI Piemonte), TECH-01 (audit DDL PG9, target ora PG18)
- **ADR-016**: ~~SC67, BAT-03~~ ✅ chiusi; ADR superato da ADR-028 (27/11/2026)
- **ADR-017**: ~~INT-03 (acronimo LIS + spec integrazione)~~ ✅ chiuso 06/08/2026 (superseded by ADR-020)
- **ADR-019**: ~~GOV-02 (validazione `[PROPOSTA]` struttura PDF)~~ non più bloccante — **frontend** CDU-06 fuori scope (ADR-021, 06/08/2026). ⚠️ Se la generazione PDF è server-side, l'endpoint rientra nel vincolo di compatibilità (precisazione 22/09/2026). 🔄 Ripreso da ADR-022 (25/09/2026)
- **ADR-020**: individuare integrazione LIS/RIS nel sorgente AS-IS (dipende da INT-04 accesso repo, TECH-01 audit) — ⚠️ **non rilevata dalla ricognizione Exprivia del 22/09/2026**; ADR confermato `accepted` con verifica pendente, punto articolato in ~~L1 (endpoint SOAP esposti non segnalati)~~ ✅ chiusa 25/09/2026: `/services/ConsprefService` esiste e va mantenuto, + L2 (acquisizione da sistemi di reparto) + verifica `fonte_id` su `consprefdb`
- **ADR-021**: correggere SRS §1/§2/§3 e catalogo CDU per riflettere il perimetro (solo dopo conferma utente) — **recependo la precisazione FE/BE del 22/09/2026**; ~~verificare compatibilità dati/API con Webapp Cittadino esistente~~ ✅ chiuso 22/09/2026 (**sì, deve restare compatibile**); nuovo aperto: elenco endpoint AS-IS invocati dalla Webapp Cittadino come riferimento di non-regressione; ✅ Deleghe fuori perimetro anche lato BE (25/09/2026)
- **ADR-022**: collocazione nell'SRS (CDU-06 a due attori o CDU-09/10), verifica `pdf_informativa` valorizzato, informative storiche sì/no, voce backlog FE
- **ADR-023**: aggiornamento OpenAPI BE Operatore
- ~~**ADR-024**: campo destinazione nell'OpenAPI dei servizi endpoint per le aziende (PULL-09)~~ chiuso il 02/12/2026
- **ADR-028**: accettazione di NE e stati su `ConsensoBeService` a carico di CSI

---

## Workflow ADR

1. **Nuova decisione architetturale** → bozza ADR con `status: proposed`
2. **Discussione + validazione** → status → `accepted` + data + deciders
3. **Decisione modificata** → nuovo ADR con `supersedes: [ADR-NNN]`; il vecchio diventa `superseded-by: [ADR-MMM]`
4. **Decisione abbandonata** → `deprecated` con motivazione
5. **Verifica coerenza** → `adr verify` (ruflo-adr skill) per dangling refs / supersede cycles
