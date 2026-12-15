---
{"dg-publish":true,"permalink":"/riassunto/manutenzione-endpoint-asr/","dg-note-properties":{}}
---

# Manutenzione endpoint ASR (start/stop servizi) — SRS §7.4

**Perimetro:** BE ✅ + messaggio di indisponibilità nella webapp — Riferimenti: SRS v10 §7.4, §6.17; verbale CSI 11/06/2026 (punto 5), call 20/07/2026; `Manutenzione-endpoint_diagramma-sequenza.md`; ADR-027 (proposta A+D del 06/11/2026: in V1.0 solo operatore, da confermare con CSI, ST-11).

> ⛔ **Fuori dal flusso di sviluppo V1.0 (risposte CSI del 27/11/2026):** CSI non chiede lo sviluppo dell'allineamento di un nuovo endpoint. Il pregresso lo migrano le ASR fuori linea, come oggi, e CSI fa un export della base dati se un'azienda non può recuperarlo. Escono lo snapshot (pulsante, CSV, stati DA_ALLINEARE, IN_CORSO e COMPLETATO, blocco delle acquisizioni) e la manutenzione dell'endpoint (BE-25 e BE-25b pending). Resta la gestione del nuovo endpoint da CDU-14. Il testo sotto resta come storia. Le rotte per le aziende (`/api/v1/endpoints/...`) sono state tolte dal codice il 30/11/2026 (dev BE, 15/12/2026).

## Cosa fa

Permette a un'ASR di dichiarare che il proprio sistema è **in manutenzione**. Per tutta la finestra il sistema regionale:
- **sospende le notifiche** (BATCH-01/BATCH-02) verso i sistemi di quell'azienda;
- **blocca l'acquisizione** di consensi per quell'azienda (CDU-09, CDU-03);
- mostra nella webapp un **messaggio di indisponibilità** per i servizi di quell'ASR.

Non è un CDU numerato ed è distinto da CDU-17: non c'è un nuovo endpoint da allineare. In **V1.0** l'inizio e la fine li imposta l'**operatore di configurazione** da CDU-14, su richiesta dell'ASR (proposta A+D, ST-11). La dichiarazione diretta dal SIA è lo scenario futuro, non esposto.

## Flusso V1.0 (operatore)

1. L'azienda chiede la manutenzione, fuori dal sistema, come oggi.
2. L'operatore di configurazione, da CDU-14, imposta `stato = IN_MANUTENZIONE`: webapp → BFF → `PATCH /internal/v1/backoffice/endpoint/{endpId}/stato`.
3. Il sistema blocca l'acquisizione per l'azienda, sospende le notifiche verso i suoi sistemi e segnala il blocco alla webapp.
4. Alla fine l'operatore imposta `stato = ATTIVO` (SRS rev. 1.29). Il sistema sblocca, riprende le notifiche (i record rimasti in coda partono al ciclo successivo di BATCH-01) e segnala la ripresa alla webapp. I «dati dell'ultimo invio» non servono: BATCH-01 sa già cosa non ha inviato.

## Flusso scenario futuro (SIA chiamante, non esposto in V1.0)

⚠️ Richiede uno sviluppo da parte delle ASR (un client per il nuovo servizio), **oggi non previsto**: le ASR non devono adeguarsi.

1. L'azienda, su un canale autenticato da definire con un nuovo ADR, chiama `PATCH /api/v1/endpoints/{endp_id}/stato` con `stato = IN_MANUTENZIONE`. ~~In mutual TLS (decisione dedotta).~~
2. Come al passo 3 di V1.0.
3. Alla fine il SIA dichiara la ripresa (`stato = ATTIVO`) e comunica i dati dell'ultimo invio riuscito. Il sistema sblocca e riprende le notifiche come in V1.0.

## Come svilupparlo

- **Modello dati:** SRS rev. 1.18 (§7.4) separa `IN_MANUTENZIONE` e `PATCH .../stato` da `stato_allineamento` e dal `PATCH .../stato-allineamento` di CDU-17. Orientamento: colonna di stato dedicata dell'endpoint; il dettaglio resta alla progettazione (decisione Exprivia, non CSI: BE-17).
- Effetto sulle acquisizioni (proposta Exprivia, BE-17): stesso blocco della precondizione `IN_CORSO` di CDU-09, esteso a CDU-10/11; consultazione CDU-08 libera.
- Servizio di dominio "disponibilità azienda" interrogato da:
  - servizi di salvataggio consenso → errore di indisponibilità;
  - BATCH-01/02 → salto dei record dell'azienda, lasciati `DA_INVIARE`;
  - CDU-08/Form Renderer → azioni disabilitate e messaggio.
- **V1.0:** la manutenzione la imposta solo la webapp (CDU-14, BFF con chiave condivisa) con la rotta dell'operatore `PATCH /internal/v1/backoffice/endpoint/{endpId}/stato`. ~~La rotta per le aziende (`PATCH /api/v1/endpoints/{endp_id}/stato`) resta nel codice, non esposta.~~ Tolta dal codice il 30/11/2026. La rotta dell'operatore serve anche a togliere una manutenzione dimenticata (BE-25b). ⚠️ **Per il dev BE:** il BFF passa solo il CF dell'operatore **dopo il login** (al login passa anche token e `ipBrowser` per LCCE, INT-09). L'ente è quello dell'endpoint scelto e per l'operatore non c'è filtro sull'ente, perché lavora su tutte le aziende. Gli `X-APIM-*` non si scartano: senza la chiave condivisa la richiesta è rifiutata tutta con 401; con la chiave vengono letti come arrivano, quindi la chiave resta solo al BFF (rischio ST-14). ~~API esposta alle aziende in mutual TLS (decisione dedotta).~~ Esposizione al SIA: non prevista, richiederebbe uno sviluppo da parte delle ASR ([[wiki/docs/adr/ADR-027-architettura-senza-api-manager\|ADR-027]]).
- Estendere l'OpenAPI (CDU-15/16/17) o definire un CDU dedicato. Il punto è ancora aperto.
- Audit e tracciatura di ogni cambio di stato.

## Stato di sviluppo (dev BE, 02/11/2026)

Pubblicato su DEV secondo le risposte del 30/10:
- colonna `stato_endpoint` su `cons_t_endpoint`, valori `ATTIVO` e `IN_MANUTENZIONE`;
- servizio dell'operatore `PATCH /internal/v1/backoffice/endpoint/{endpId}/stato` (su dev dal 12/11/2026; ~~la rotta per le aziende `/api/v1/endpoints/{endp_id}/stato` resta, non esposta~~ rotta per le aziende tolta il 30/11/2026); azienda in manutenzione finché almeno un suo endpoint lo è;
- bloccati solo i consensi aziendali di quell'azienda, su tutti i canali (anche SOAP); i regionali si registrano e la notifica resta in coda;
- BATCH-01 lascia in coda le notifiche verso l'azienda e le invia a fine manutenzione;
- stato esposto nelle GET di enti, endpoint e cruscotto con `aziendaInManutenzione` e `statoEndpoint`; nella lista consensi gli stessi campi arrivano da `informativa/find`; nel form `regole.bloccato_manutenzione` arriva con BE-05;
- manutenzione e allineamento si escludono: 409;
- audit: in V1.0 in `csi_log_audit.utente` il CF dell'operatore (dalla sessione); nello scenario futuro il codice dell'ente del chiamante.

Testo per l'OpenAPI (PULL-09): `PATCH /internal/v1/backoffice/endpoint/{endpId}/stato`, corpo `stato` (`IN_MANUTENZIONE` o `ATTIVO`). ~~Il campo `dati_ultimo_invio` esiste solo sulla rotta per le aziende, non esposta (proposta A+D).~~ Tolto con la rotta per le aziende il 30/11/2026. Risposte: 200; 400 stato non ammesso; 401 chiamata senza chiave condivisa valida; 404 endpoint inesistente; 409 endpoint già nello stato richiesto o allineamento in corso. `PATCH .../stato-allineamento`: 409 se l'endpoint è `IN_MANUTENZIONE`. In V1.0 il servizio è chiamato solo tramite BFF, non è esposto alle aziende.

## Punti aperti

- Esposizione: rientra nello swagger CDU-17 insieme ai servizi endpoint (PULL-09).
- Granularità: il PATCH è per endpoint, ma l'effetto è sull'intera azienda (SRS §7.4). Proposta del 30/10/2026 (risposta al dev BE, BE-25): azienda in manutenzione finché almeno un suo endpoint è `IN_MANUTENZIONE`.
- Consensi regionali con una sola azienda in manutenzione: il consenso si registra, la notifica verso quell'azienda resta in coda (proposta Exprivia).
- Casi particolari (proposta Exprivia): un endpoint in allineamento (CDU-17) non va in manutenzione e viceversa, errore 409.
- Esposizione alle aziende e autenticazione: **in V1.0 solo l'operatore** da CDU-14 (proposta A+D, da confermare con CSI, ST-11). Vincolo: nessun adeguamento da parte delle ASR. ~~Mutual TLS come CDU-17 (decisione dedotta).~~ Sblocco di una manutenzione dimenticata: l'operatore da CDU-14 (BE-25b, n. 14; ex BE-26), senza limite automatico in V1.0.
- Uso dei «dati dell'ultimo invio»: in V1.0 non usati; restano per lo scenario futuro (eventuale reinvio?).
