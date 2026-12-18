# Sandbox e produzione

## Il portale sviluppatori

Nel portale `/infra` lo sviluppatore:

1. crea la propria **organizzazione** (ragione sociale verificata, che il cliente vedrà nel consenso);
2. crea l'**app** e ne compila la **versione**: nome, sito, indirizzi di ritorno esatti, scope
   richiesti con il motivo, informativa privacy, condizioni, email di assistenza, ruolo privacy
   (responsabile o titolare del trattamento) e, per ogni scope di scrittura, se l'app agisce
   **in automatico** o **solo su conferma** di un suo operatore. Se manca un dato, l'invio risponde
   `consent_incomplete` con il nome del campo. L'anteprima «Come la vedrà il cliente» mostra la
   schermata di consenso;
3. crea il **client della sandbox** (scheda «Credenziali») e configura il **webhook** della sandbox
   con l'API (`references/webhook.md`).

Alcune operazioni non sono mai automatiche, qualunque cosa dichiari la versione: invii alla PA,
trasmissione delle fatture allo SdI, rimborsi, cauzioni, annullamenti di prenotazioni.

## Sandbox

| Cosa | Sandbox | Produzione |
|---|---|---|
| API | `https://sandbox.api.smartstayos.com` | `https://api.smartstayos.com` |
| client | `ssc_test_…` | `ssc_…` |
| token | `sat_test_…`, `satr_test_…` | `sat_…`, `satr_…` |
| indirizzi di ritorno | anche `http://localhost`, `http://127.0.0.1` | solo `https` |
| scope | tutti quelli richiesti nella versione, anche in bozza | solo quelli approvati nella versione attiva |
| webhook | solo con l'API | portale o API |

Nella sandbox l'app si collega solo ai **tenant di prova** dei membri dell'organizzazione: lo
sviluppatore entra nell'ambiente di prova («Inizia nella sandbox») e autorizza l'app dal proprio
tenant di prova. I dati sono finti e non parte nessun invio reale.

## Verso la produzione

1. **Revisione**: la versione inviata passa dalla revisione di SmartStay, scope per scope.
2. **Certificazione** delle capacità che l'app dichiara, con le prove richieste.
3. **Autorizzazione alla produzione**: solo dopo, il portale crea il client `ssc_…`.

Il codice non cambia: cambiano base URL, client e segreti. Tieni gli ambienti separati in
configurazione, non in rami del codice.

## Limiti

- 120 richieste al minuto per collegamento. Ogni risposta porta `RateLimit-Policy` e `RateLimit`;
  il 429 porta `Retry-After`. Su 429 o 503 riprova con attesa crescente solo le letture e le azioni
  con chiave di idempotenza.
- Le azioni con effetti esterni partono subito con i permessi di chi ha autorizzato l'app: chiedi
  prima l'anteprima con `dry_run: true` dove l'azione la offre. Le regole di idempotenza e di
  ritentativo sono quelle della skill `smartstay-os-api` (`errori-e-limiti`).
- Ogni risposta porta `X-Request-Id`: citalo quando apri una richiesta di assistenza.
