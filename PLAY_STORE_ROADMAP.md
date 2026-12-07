# Roadmap Google Play Store (3–4 settimane) — Alberi Daily

Guida operativa per pubblicare **Alberi Daily** sullo store più semplice (**Google Play** tramite **TWA / Bubblewrap**, riutilizzando al 100% la PWA attuale senza riscrivere nulla) mentre si raccolgono le metriche del [GO_KILL_TEST_PLAN.md](GO_KILL_TEST_PLAN.md).

---

## Settimana 0 (Oggi — 30 minuti, prerequisiti live)

- [x] *(verificato 07/12)* **Firebase Console → Authentication → Sign-in method**: verificare che **Anonimo** sia abilitato (oltre a Email/Password e Google).
- [x] *(pubblicate 07/12, Claude Code)* **Firebase Console → Firestore → Regole**: incollare e pubblicare le nuove `firestore.rules` (includono: `timeSeconds` immutabile in `update` e `delete` consentito al proprietario per l'eliminazione account).
- [x] *(verificato 07/12: c'e')* **Firebase Console → Authentication → Impostazioni → Domini autorizzati**: verificare che `fabcarim.github.io` (e l'eventuale futuro dominio custom) sia presente.
- [ ] **Test live su telefono reale (Android + iPhone)**:
  - Giocare un 5×5 e un 10×10 / 12×12 (controllare che la griglia non sbordi orizzontalmente).
  - Provare il tocco prolungato (croce ❌), Annulla, vittoria automatica e condivisione link.
  - Creare un account di test, completare un puzzle, poi aprire **📊 Statistiche → Elimina account** e verificare che scompaia da Auth, `users/{uid}` e `leaderboard`.
  - Verificare `https://fabcarim.github.io/alberi-dendi/privacy.html` e `delete-account.html`.

---

## Settimane 1–2 (Metriche GO/KILL + burocrazia Play Store)

- [ ] **Aprire account Google Play Console** (25 \$ una tantum). Richiede verifica identità (1–3 giorni).
- [ ] **Decidere il dominio definitivo (molto consigliato farlo PRIMA di pubblicare)**:
  - Una TWA su Google Play è legata permanentemente a un dominio tramite `/.well-known/assetlinks.json`.
  - **Opzione consigliata**: dominio custom (es. `alberidaily.com`, ~10 €/anno) puntato a GitHub Pages (o Cloudflare Pages / Netlify).
  - **Opzione costo zero**: restare su `https://fabcarim.github.io/alberi-dendi/` (richiede di creare il repo `fabcarim/fabcarim.github.io` per servire `https://fabcarim.github.io/.well-known/assetlinks.json` alla root del dominio).
- [ ] **Chiarire il nodo IP "Giorgio Dendi"**:
  - La meccanica di gioco (*Star Battle / Alberi*) è generica, ma usare il nome di una persona/autore in una app su store senza autorizzazione scritta può causare rigetto o contestazioni.
  - Scegliere prima del lancio: **autorizzazione scritta di Giorgio Dendi** oppure **rimozione del nome** da `index.html`, `i18n.js`, URL e scheda store (brand neutro: *Alberi Daily*).
- [ ] **Reclutare almeno 12–15 tester Android** (amici, familiari, community giocatori attuali):
  - Per i nuovi account Google Play personali, Google impone **14 giorni consecutivi di Closed Testing con almeno 12 tester opt-in** prima di sbloccare la pubblicazione in Produzione. Preparare le loro email Google in anticipo azzera i ritardi.

---

## Settimana 3 (Build TWA con Bubblewrap + Closed Testing)

### 1. Generare il pacchetto Android (`.aab`) con Bubblewrap
Serve Node.js installato (già presente su questo PC):

```bash
mkdir alberi-twa
cd alberi-twa
npx @bubblewrap/cli init --manifest=https://TUO-DOMINIO/manifest.json
```

Durante il wizard:
- **Application ID**: es. `com.alberidaily.app` (univoco, non modificabile dopo la pubblicazione).
- **Display mode**: `standalone`.
- **Signing key**: lasciare creare la keystore (e **fare backup sicuro** del file `.keystore` + password!).
- Compilare il bundle per Play Store:

```bash
npx @bubblewrap/cli build
```

Output principale: `app-release-bundle.aab`.

### 2. Rimuovere la barra URL di Chrome (`assetlinks.json`)
- Caricare `app-release-bundle.aab` su Play Console (traccia **Closed Testing**).
- In Play Console → **Setup → App signing**, copiare il **SHA-256 certificate fingerprint** della *App signing key* di Google.
- Creare il file `/.well-known/assetlinks.json` alla root del dominio:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.alberidaily.app",
    "sha256_cert_fingerprints": ["INSERIRE_SHA256_DA_PLAY_CONSOLE"]
  }
}]
```

### 3. Completare la scheda Google Play Console
- **Asset grafici**:
  - Icona app 512×512: già pronta (`icons/icon-512.png`).
  - Feature graphic 1024×500 (possiamo generarla con uno script Python analogo a `tools/make_og_image.py`).
  - 4–6 screenshot da telefono (griglia 7×7 in gioco, vittoria + streak, classifica, sfida 12×12) in IT e EN.
- **Privacy & Data Safety (già pronti!)**:
  - Privacy Policy URL: `https://TUO-DOMINIO/privacy.html`
  - Account Deletion URL: `https://TUO-DOMINIO/delete-account.html`
  - Dati dichiarati: Email/User ID (autenticazione, funzionalità app), App activity / analytics (opzionale, con consenso).
  - Contatto sviluppatore: casella dedicata dell'app (da creare; segnaposto `contact-email` in privacy.html e delete-account.html).
- **Content Rating (IARC)**: questionario ~3 minuti → PEGI 3 / Everyone.
- **Avviare i 14 giorni di Closed Testing** inviando il link opt-in ai 12+ tester.

---

## Settimana 4 (Verifica GO/KILL + Lancio in Produzione)

- [ ] **Controllare le metriche delle 3–4 settimane** (GA4 + Firestore):
  - Retention D7 / D30 (`GO_KILL_TEST_PLAN.md`: target D7 > 20%, D30 > 10%).
  - Nuovi ingressi da link condivisi (`users` su Firestore con `referral_ref != null`).
  - Installazioni PWA (`pwa_installed`).
- [ ] **Al termine dei 14 giorni di Closed Testing**: inviare richiesta di accesso alla **Produzione** su Google Play Console e pubblicare!

---

## Step successivo (solo dopo il lancio Android, se i numeri sono GO)
- **Apple App Store (iOS)** tramite **Capacitor** (riuso ~95% del codice web):
  1. Aggiungere **Sign in with Apple** (obbligatorio su iOS se esiste Google Sign-In).
  2. Sostituire il login Google popup con il plugin nativo Capacitor.
  3. Aggiungere **notifiche push locali giornaliere** ("Il puzzle di oggi è pronto!") per dare valore nativo (Apple Guideline 4.2) e alzare la retention.
  4. Account Apple Developer (99 \$/anno) + build su Mac/Xcode.
