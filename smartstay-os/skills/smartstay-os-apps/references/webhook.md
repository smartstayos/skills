# Webhook dell'app

Un'app non registra endpoint cliente per cliente (`/v1/webhook-endpoints` le risponde
`app_webhook_config_required`). Dichiara **una volta per ambiente** indirizzo ed eventi; SmartStay
crea un endpoint per ogni cliente che collega l'app e gli manda solo gli eventi coperti dagli scope
che quel cliente ha concesso.

## Configurare

- **Produzione**: dal portale `/infra`, dettaglio app, scheda «Webhook», oppure con l'API.
- **Sandbox**: solo con l'API, con le credenziali `ssc_test_…` su `https://sandbox.api.smartstayos.com`.

```bash
# Leggere la configurazione (mai il segreto, solo il prefisso)
curl -u "$SMARTSTAY_CLIENT_ID:$SMARTSTAY_CLIENT_SECRET" \
  https://api.smartstayos.com/v1/app/webhook-config

# Prima configurazione: url ed event_types obbligatori
curl -X PUT -u "$SMARTSTAY_CLIENT_ID:$SMARTSTAY_CLIENT_SECRET" \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://app.example/hooks/smartstay","event_types":["*"]}' \
  https://api.smartstayos.com/v1/app/webhook-config
```

- `url`: `https://`, un nome di dominio (non un IP), porta 443.
- `event_types`: tipi singoli (`booking.created`), famiglie (`checkin.*`) o `*`; i jolly prendono
  anche gli eventi che verranno aggiunti.
- `rotate_secret: true` genera un segreto nuovo.
- Il segreto `whsec_…` esce **una volta**, nella risposta della prima configurazione e di ogni
  rotazione: salvalo subito nel secret manager.
- Le modifiche successive mandano solo ciò che cambia. Il nuovo indirizzo vale per tutti i clienti
  collegati.
- Tetto: 10 chiamate al minuto fra GET e PUT per app e ambiente (`429 rate_limited`, `Retry-After`).

## Cosa arriva

```
POST https://app.example/hooks/smartstay
SmartStay-Signature: t=1700000000,v1=<hex>
SmartStay-Event-Id: <uuid>
SmartStay-Event-Type: booking.updated
SmartStay-Connection-Id: <uuid>

{"id":"<uuid>","type":"booking.updated","api_version":"…","created_at":"…",
 "connection_id":"<uuid>","data":{"object":"booking","id":"<uuid>", …}}
```

- `connection_id` dice **di quale cliente** è l'evento: è la chiave per trovare i suoi token.
- `data` è minimo: id, stati, date, nomi dei campi cambiati. Nomi, recapiti, importi e testi non
  ci sono: si leggono con l'API, con il token di quel cliente.
- Famiglie e scope: `booking.*` arriva solo con `bookings:read`, `checkin.*` con `checkin:read`,
  `cleaning.*` con `housekeeping:read`, `message.*` con `comms:read`, `review.*` con
  `reviews:read`. Uno scope tolto ferma gli eventi della sua famiglia, anche quelli già in coda.

## Eventi di controllo

Arrivano a ogni app con un webhook configurato, senza dati del cliente:

| Evento | `data` | Cosa fare |
|---|---|---|
| `connection.created` | `object: connection`, `status`, `scopes` | un cliente ha collegato l'app: prepara il suo spazio, chiedi l'export |
| `connection.updated` | `status`, `scopes` | sono cambiati gli scope concessi: adegua cosa leggi |
| `connection.revoked` | `status`, `reason` | scollegata: smetti di chiamare l'API per quel cliente, cancella i token |
| `export.completed` / `export.failed` | `object: export`, `id`, `status`, `error_code` | l'export iniziale è pronto o è fallito (`references/feed-ed-export.md`) |

Dopo `connection.revoked` non arrivano più eventi di quel cliente; gli altri clienti non ne
risentono.

## Verificare la firma

`SmartStay-Signature: t=<unix>,v1=<firma>`: HMAC-SHA256 con chiave il segreto intero (`whsec_…`)
sul testo `t + "." + corpo grezzo`, in esadecimale. Durante le 24 ore dopo una rotazione l'header
porta **due** `v1=` (segreto nuovo e precedente): l'evento è valido se una delle due coincide.

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';

export function verify(header: string, rawBody: string, secrets: string[]): boolean {
  const parts = header.split(',').map((p) => p.trim().split('='));
  const t = parts.find(([k]) => k === 't')?.[1];
  const firme = parts.filter(([k]) => k === 'v1').map(([, v]) => v);
  if (!t || Math.abs(Date.now() / 1000 - Number(t)) > 300) return false;
  return secrets.some((s) => {
    const atteso = Buffer.from(createHmac('sha256', s).update(`${t}.${rawBody}`).digest('hex'));
    return firme.some((f) => f.length === atteso.length && timingSafeEqual(Buffer.from(f), atteso));
  });
}
```

Usa il corpo così come arriva, prima di qualunque parsing. Durante una rotazione tieni in
`secrets` sia il segreto nuovo sia il precedente.

## Rispondere e deduplicare

- 2xx entro 10 secondi, poi elabora in coda. Qualunque altra risposta o il silenzio fanno
  ritentare con attesa crescente: lo stesso evento può arrivare più volte, quindi deduplica su
  `SmartStay-Event-Id`.
- L'ordine di arrivo non è garantito: per lo stato attuale rileggi la risorsa con l'API.
- Se l'app è stata ferma, recupera con il feed (`references/feed-ed-export.md`), non chiedendo di
  rispedire tutto.
