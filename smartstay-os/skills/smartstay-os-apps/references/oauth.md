# Collegamento OAuth

Authorization code con PKCE (S256), client confidenziale. Gli indirizzi esatti per ambiente stanno
nella spec, in `components.securitySchemes.appOAuth`; in produzione sono
`https://api.smartstayos.com/oauth/authorize`, `/oauth/token`, `/oauth/revoke`.

## Credenziali

| Cosa | Formato | Dove |
|---|---|---|
| client della sandbox | `ssc_test_` + 32 esadecimali | portale `/infra`, dettaglio app, scheda «Credenziali» |
| client di produzione | `ssc_` + 32 esadecimali | stessa scheda, solo con l'app autorizzata alla produzione |
| segreto del client | `sscs_` + 43 caratteri | si vede una volta sola; ruotato, il precedente vale ancora 24 ore |
| token d'accesso | `sat_…` (`sat_test_…` in sandbox) | 1 ora |
| refresh token | `satr_…` (`satr_test_…`) | 30 giorni, si usa una volta |

Un token di un ambiente non vale nell'altro.

## 1. Mandare il cliente all'autorizzazione

Dal backend genera un `code_verifier` casuale (43–128 caratteri) e uno `state` legato alla sessione
dell'utente, salvali, poi reindirizza il browser:

```
GET https://api.smartstayos.com/oauth/authorize
  ?response_type=code
  &client_id=ssc_...
  &redirect_uri=https://app.example/smartstay/callback
  &scope=bookings:read properties:read
  &state=...
  &code_challenge=BASE64URL(SHA256(code_verifier))
  &code_challenge_method=S256
```

- `code_challenge_method` è sempre `S256`; la challenge è base64url senza padding, 43 caratteri.
- `redirect_uri` deve coincidere **esattamente** con uno dichiarato nella versione. In produzione
  solo `https`; `http://localhost` e `http://127.0.0.1` valgono solo per il client della sandbox.
- `scope` separati da spazio; omesso, chiede tutti quelli consentiti al client. In produzione solo
  gli scope approvati nella versione attiva.
- `resource` è facoltativo; se lo passi è la base dell'API con `/v1`. Altri valori: `invalid_target`.

## 2. Il ritorno

Il browser torna su `redirect_uri` con `code` e `state`, oppure con `error=access_denied`. Controlla
che `state` sia quello emesso per quella sessione, altrimenti scarta. Il codice vale 60 secondi e si
usa una volta.

## 3. Scambiare il codice (solo dal backend)

```bash
curl -X POST https://api.smartstayos.com/oauth/token \
  -u "$SMARTSTAY_CLIENT_ID:$SMARTSTAY_CLIENT_SECRET" \
  -d grant_type=authorization_code \
  -d code=... \
  -d redirect_uri=https://app.example/smartstay/callback \
  -d code_verifier=...
```

Il segreto va **solo** in `Authorization: Basic` (`client_secret_basic`); nel corpo la richiesta è
rifiutata con `invalid_request`. La risposta porta `access_token`, `refresh_token`, `expires_in` e
`scope` (quelli concessi davvero). Salva i token per cliente, cifrati a riposo. Poi chiama
`GET /v1/me` con `Authorization: Bearer sat_…`: risponde con il tenant del cliente collegato.

## 4. Rinnovo

```bash
curl -X POST https://api.smartstayos.com/oauth/token \
  -u "$SMARTSTAY_CLIENT_ID:$SMARTSTAY_CLIENT_SECRET" \
  -d grant_type=refresh_token \
  -d refresh_token=satr_...
```

Rinnova poco prima della scadenza o su `401 invalid_token`. Ogni rinnovo dà un refresh nuovo e
invalida quello usato: scrivi il nuovo refresh nel database **prima** di usare il token d'accesso,
in una transazione o con un lock per collegamento. Due processi che rinnovano insieme lo stesso
refresh fanno scattare la protezione contro il furto: SmartStay revoca tutti i token, scollega l'app
e risponde `invalid_grant`.

## 5. Collegamento consegnato da un partner white label

Quando l'app la autorizza un partner che gestisce il cliente con il proprio marchio, l'app non passa
da `/authorize`: riceve un codice di consegna (64 esadecimali, monouso, 24 ore) e lo scambia, sempre
con `client_secret_basic`:

```bash
curl -X POST https://api.smartstayos.com/oauth/token \
  -u "$SMARTSTAY_CLIENT_ID:$SMARTSTAY_CLIENT_SECRET" \
  -d grant_type=urn:smartstay:params:oauth:grant-type:partner_grant \
  -d code=...
```

La risposta è quella dello scambio normale. `503 temporarily_unavailable` si ripete con attesa
crescente.

## 6. Revoca

`POST /oauth/revoke` con `token=` e la stessa autenticazione Basic (RFC 7009). Revocare un refresh
revoca anche i token nati da lui; un token sconosciuto non dà errore. Il cliente può scollegare
l'app da SmartStay OS (Impostazioni → Connessioni → App collegate): la chiamata successiva risponde
`connection_revoked` e arriva il webhook `connection.revoked`.

## Errori del collegamento

| Codice | Dove | Cosa fare |
|---|---|---|
| `invalid_client` | authorize, token | client o segreto sbagliati, o dell'ambiente sbagliato (`ssc_test_` in sandbox) |
| `invalid_request` | authorize, token | parametro mancante, `redirect_uri` non dichiarato, segreto nel corpo |
| `invalid_scope` | authorize | scope non richiesto nella versione o non approvato in produzione |
| `unauthorized_client` | authorize | app non attiva o non autorizzata in questo ambiente |
| `invalid_target` | authorize | `resource` diverso dalla base dell'API |
| `access_denied` | ritorno | il cliente ha rifiutato: non riprovare in automatico |
| `invalid_grant` | token | codice scaduto, già usato, di un altro client, `code_verifier` o `redirect_uri` diversi; refresh scaduto, revocato o riusato |
| `invalid_token` | API | token d'accesso scaduto: rinnova |
| `connection_revoked` | API | il cliente ha scollegato l'app: ferma il lavoro per lui |
| `guarantor_invalid` | API | chi aveva autorizzato non ha più il permesso: serve una nuova autorizzazione |
| `scope_not_authorized` | API | lo scope della rotta non è stato concesso: chiedilo con una nuova autorizzazione |
| `app_unavailable` | API | app sospesa o non autorizzata in questo ambiente |
| `platform_disabled` | API | piattaforma delle app spenta in questo ambiente |
