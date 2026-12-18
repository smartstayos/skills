# Export iniziale e feed delle modifiche

I webhook sono il canale principale. L'export dà la fotografia di partenza di un cliente appena
collegato; il feed recupera ciò che l'app può aver perso. Insieme garantiscono di non perdere nulla.

## Export iniziale

Con il token `sat_` del cliente:

```bash
# Quali risorse si possono esportare con gli scope concessi
curl -H "Authorization: Bearer $SAT" https://api.smartstayos.com/v1/exports/resources

# Chiedere l'export (fino a 60 risorse)
curl -X POST -H "Authorization: Bearer $SAT" -H 'Content-Type: application/json' \
  -d '{"resources":["properties","bookings","checkins","conversations","conversation_messages"]}' \
  https://api.smartstayos.com/v1/exports
```

- Copre tutto ciò che l'API restituisce a quel token, nella stessa forma delle rotte: case,
  prenotazioni, pulizie, task, danni, check-in e ospiti, contatti (con l'add-on Guest CRM del
  cliente), personale, conversazioni e messaggi, giacenze, tariffe e disponibilità, dati fiscali con
  i loro scope, code operative. Mai documenti o numeri d'identità, file, credenziali, IBAN.
- Risposta `202` con `id`, `status` e `watermark`. Uno ogni 24 ore per collegamento
  (`429 export_rate_limited` con `Retry-After`).
- Quando è pronto arriva il webhook `export.completed` (o `export.failed`), oppure si controlla
  `GET /v1/exports/{id}`: `status`, `manifest` con risorse, righe, file, byte e impronta SHA-256.
- Ogni file si scarica con `GET /v1/exports/{id}/download?resource=<nome>&part=<n>`: la risposta dà
  un URL firmato valido 60 secondi. I file sono NDJSON, una riga per record, blocchi da 1.000.
  Verifica l'impronta prima di importare. I file scadono 24 ore dopo il completamento.
- Errori: `scope_not_authorized` (scope tolto: l'export non vale più), `addon_required` (contatti
  senza Guest CRM), `export_not_ready`, `export_expired`. Un export molto grande con i messaggi può
  superare il limite di dimensione: in quel caso chiedi `conversation_messages` in un export a parte.

## Feed dal watermark

Dopo aver importato la fotografia, leggi le modifiche successive partendo dal `watermark`:

```
GET /v1/changes?cursor=<watermark>
```

- Ogni pagina ha `events`, `next_cursor` e `has_more`. Continua con `next_cursor` finché
  `has_more` è `false`; quel `next_cursor` si conserva per la volta dopo.
- La posizione confermata avanza solo quando chiedi la pagina successiva: se l'app cade a metà,
  riparte dall'ultima pagina chiesta. Gli eventi possono ripetersi: deduplica sull'`id`.
- Una riconciliazione nuova ogni 20 minuti per collegamento (`429 reconcile_budget`); le pagine
  successive e i retry della stessa pagina entro 5 minuti non contano.
- `409 cursor_stale`: quel cursore è già stato usato, riparti dall'ultimo `next_cursor`.
- `410 cursor_expired`: la posizione è più vecchia della conservazione del feed (35 giorni): serve un
  export nuovo, poi il feed dal suo `watermark`.

## Feed aggregato dell'app

Per un'app con molti clienti, invece di un feed per collegamento:

```bash
curl -u "$SMARTSTAY_CLIENT_ID:$SMARTSTAY_CLIENT_SECRET" \
  "https://api.smartstayos.com/v1/app/changes?cursor=..."
```

- Credenziali del client in Basic, non un token di un cliente.
- Ogni evento porta `connection_id`, mai il tenant. In più `skipped` (collegamenti saltati per budget,
  con `retry_after`) e `expired` (collegamenti oltre la conservazione: per loro serve un export).
- Ha un tetto di chiamate al minuto per app (`429 rate_limited`). Un cursore del feed aggregato non
  vale su `/v1/changes` e viceversa.
