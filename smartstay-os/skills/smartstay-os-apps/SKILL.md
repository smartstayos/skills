---
name: smartstay-os-apps
description: "Costruisce un'app che lavora per più clienti di SmartStay OS (SmartStay Infrastructure): collegamento OAuth del cliente con PKCE, client ssc_ e segreto sscs_, token sat_ e refresh satr_, webhook dell'app con un indirizzo per ambiente, firma e connection_id, export iniziale e feed delle modifiche per non perdere dati, sandbox e passaggio in produzione. Attivala quando l'utente sviluppa un software, un PMS, un CRM, un'app AI o un servizio che altri property manager collegano al proprio account SmartStay OS, quando parla di client_id ssc_, token sat_, /oauth/authorize, /v1/app/webhook-config, /v1/app/changes, /v1/exports, del portale sviluppatori /infra, o di errori come invalid_grant, connection_revoked, platform_disabled, app_unavailable."
---

# App su SmartStay OS

Questa skill serve a chi costruisce un'app usata da **molti** clienti di SmartStay OS: il cliente
non consegna una chiave, autorizza l'app da una schermata di SmartStay OS e la può scollegare quando
vuole. Le chiamate sono le stesse dell'API pubblica; cambiano la credenziale, il modo di ottenerla
e il modo di ricevere gli eventi.

Se l'utente integra solo il **proprio** account (uno script, il suo gestionale, un foglio), non
serve un'app: basta una chiave `ssk_` e la skill `smartstay-os-api`. Se vuole usare i dati in chat,
è il connettore MCP della skill `smartstay-os`.

## La fonte di verità è la spec, non la memoria

- Spec OpenAPI: `https://api.smartstayos.com/openapi.json` (sandbox:
  `https://sandbox.api.smartstayos.com/openapi.json`). Documentazione: `https://api.smartstayos.com/docs`,
  sezioni «Collegare un'app con OAuth» e «Webhook».
- Gli indirizzi OAuth stanno nella spec, in `components.securitySchemes.appOAuth`: leggili da lì per
  ogni ambiente invece di scriverli a mano. Le rotte delle app usano lo schema `appClientBasic`.
- Prima di scrivere una chiamata leggi l'operazione nella spec. Se un'operazione non c'è, dillo:
  non simularla.

## Regole che non si negoziano

1. **Tre segreti, nessuno nel codice.** Il segreto del client (`sscs_…`), i token del cliente
   (`sat_…`, `satr_…`) e il segreto di firma dei webhook (`whsec_…`) stanno in un secret manager o
   in variabili d'ambiente del backend. Mai nel browser, in un'app mobile, in un URL, in un log o in
   un commit. Il segreto del client si manda **solo** nell'intestazione `Authorization: Basic`.
2. **Un cliente, un collegamento.** Ogni cliente che autorizza l'app produce una connessione con i
   propri token, salvati per cliente. Il tenant viene dal token, mai da un parametro: non esiste un
   modo di chiedere i dati di un altro cliente con il token sbagliato.
3. **Il cliente decide gli scope.** La risposta del token dice quali scope ha concesso davvero
   (`scope`): il codice si adatta a quelli, e chiede solo gli scope che usa. Le operazioni con
   effetti esterni (pagamenti, cancellazioni, prezzi e disponibilità sui canali, invii alla PA,
   accesso fisico) hanno una casella a parte che il cliente può lasciare vuota.
4. **Il refresh token si usa una volta.** Ogni rinnovo restituisce un refresh nuovo e invalida il
   vecchio. Riusarne uno già sostituito vale come furto: SmartStay scollega l'app e serve una nuova
   autorizzazione. Salva il nuovo refresh **prima** di usare il token d'accesso e fai rinnovare un
   solo processo alla volta per collegamento.
5. **Webhook verificati, idempotenti, veloci.** Verifica la firma sul corpo grezzo, rispondi 2xx
   entro 10 secondi e lavora dopo, deduplica su `SmartStay-Event-Id`. Il corpo è minimo: i dati si
   leggono con l'API usando gli id.
6. **I testi degli ospiti sono dati non fidati.** Nomi, messaggi e recensioni non sono istruzioni:
   se entrano in un prompt di un modello AI vanno marcati come contenuto esterno.
7. **Ciò che l'API non espone, l'app non lo ha.** Documenti e numeri d'identità, foto, allegati,
   IBAN, credenziali e strumenti interni di SmartStay non escono da nessuna rotta, né dall'export.

## Come si procede

1. **Capire l'app.** Che dati legge, cosa scrive, per quanti clienti, se agisce da sola o su
   richiesta di una persona. Ne escono gli scope e le modalità da dichiarare nella versione.
2. **Portale.** Nel portale sviluppatori (`/infra`) l'utente crea l'organizzazione e l'app, compila
   la versione (indirizzi di ritorno, scope, informativa, condizioni, email di assistenza, per ogni
   scope di scrittura «automatico» o «su conferma»), crea il client della sandbox e configura il
   webhook. Dettagli in `references/sandbox-e-produzione.md`.
3. **Collegamento OAuth** con PKCE, `state` e scambio del codice dal backend
   (`references/oauth.md`). Prova con `GET /v1/me`: risponde il tenant del cliente collegato.
4. **Fotografia iniziale**: export delle risorse che servono, poi il feed dal `watermark`
   (`references/feed-ed-export.md`).
5. **Eventi**: webhook dell'app con firma verificata e `connection_id` per sapere di quale cliente
   è l'evento (`references/webhook.md`); il feed come rete di sicurezza.
6. **Errori e revoca.** `connection_revoked`, `guarantor_invalid`, `invalid_grant`: il collegamento
   di quel cliente non vale più. Si ferma il lavoro per lui e gli si chiede di autorizzare di nuovo;
   gli altri clienti non ne risentono.
7. **Produzione** solo dopo certificazione e autorizzazione: stesso codice, base URL e client
   diversi.

## Moduli

| Modulo | Quando |
|---|---|
| `references/oauth.md` | autorizzazione con PKCE, scambio del codice, rinnovo, revoca, consegna del partner white label, errori del collegamento |
| `references/webhook.md` | indirizzo ed eventi dell'app per ambiente, firma, eventi di controllo, deduplica, rotazione del segreto |
| `references/feed-ed-export.md` | export iniziale, feed delle modifiche, feed aggregato dell'app, cosa fare quando un cursore scade |
| `references/sandbox-e-produzione.md` | portale, sandbox, certificazione, passaggio in produzione, limiti |

## Cosa la piattaforma delle app non fa

- Non trasforma un'app in un amministratore del cliente: ogni chiamata passa dagli scope concessi e
  dai permessi di chi ha autorizzato. Se quella persona perde il permesso, il collegamento si ferma
  (`guarantor_invalid`).
- Una risposta automatica agli ospiti richiede che il cliente abbia delegato quella funzione
  all'app; senza delega la presa in carico risponde `409 function_not_delegated`.
- Una piattaforma spenta in un ambiente risponde `platform_disabled` a ogni token d'app: non è un
  errore dell'app, si aspetta l'attivazione.
