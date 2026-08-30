# Spoken Ledger — install guide

I can't compile a signed .apk file myself in this chat environment (no
Android SDK / network access here), so instead I've packaged this as a
proper **installable web app**. It installs onto an Android phone as a
real app icon that opens full-screen, works offline, and needs no
browser bar. From there, turning it into a literal .apk file takes one
extra free step below if you want that specifically.

## What's in this folder
- `index.html` — the app
- `manifest.json` — makes it installable
- `service-worker.js` — makes it work offline
- `icons/` — app icons (add your own 192px/512px PNGs here)

## New in this version
- **Language toggle (EN / اردو)** — top right of the app. Switches the
  interface text and the voice-recognition language. Voice parsing also
  understands common Urdu expense/income words and Urdu-script digits.
- **Currency selector** — PKR, USD, GBP, EUR, INR, AED, SAR. Changes the
  symbol shown everywhere in the app.
- **Income tracking** — the entry form now has an Expense / Income
  toggle. Income entries use their own categories (Salary, Business,
  Freelance, Gift, Other Income) and show a green "+" amount. When you
  have income logged for a month, the header also shows Income and Net.
- **Camera photo attach** — while adding/confirming an entry, tap
  "Add photo" to attach a receipt photo (opens the camera on a phone).
  Photos are compressed and stored on-device only.
- **Download records** — at the bottom of the ledger:
  - Download this month as CSV
  - Download this month as Excel (.xlsx)
  - Download **all** records as Excel (.xlsx)

  Excel export uses the free SheetJS library loaded from a CDN — it
  needs an internet connection the *first* time you use it (the browser
  then caches it). CSV export works fully offline.

## Option A — Install directly on your phone (fastest, 2 minutes)
1. Put these files somewhere they can be opened over **https**
   (installability requires https, not a local file). Easiest free
   options:
   - **GitHub Pages**: create a free GitHub account → new repository →
     upload this folder → Settings → Pages → deploy from main branch.
     You'll get a URL like `https://yourname.github.io/spoken-ledger/`.
   - **Netlify Drop**: go to app.netlify.com/drop and drag this folder
     in — it gives you a live URL instantly, no account needed.
2. Open that URL on your Android phone in Chrome.
3. Tap the **⋮ menu → "Install app"** (or "Add to Home screen").
4. Grant microphone permission the first time you tap the mic button,
   and camera permission the first time you attach a photo.

## Option B — Get an actual .apk file (free, no coding)
Once you have the app hosted at an https URL (from Option A step 1):
1. Go to **pwabuilder.com**.
2. Paste your URL and click **Start**.
3. Click **Package for stores → Android**, then **Generate**.
4. Download the .apk (or .aab) — signed and ready to install.

## Notes on how the app works
- All expenses, income, categories, and photos are stored **only on
  your device** (browser local storage). Nothing is sent anywhere.
- Voice input uses your phone's built-in speech recognition — no
  internet is required to log an entry (except the one-time Excel
  library download noted above).
- Add custom expense categories any time via **"manage categories"**.

---

## Features that still need a real backend server

The app above is a fully client-side (static) app — that's what makes
it installable, offline, and free to host. A few of the requested
features are not things any static app can do; they genuinely need a
server, a database, and (for payments) a merchant account. These are
NOT included in the files above:

| Feature | Why it needs a backend |
|---|---|
| **Google Sign-In** | Needs a registered Google Cloud OAuth client tied to a real hosted domain, and a server to verify the login token. |
| **Paid plans (trial → Rs 199/mo, Rs 500/3mo, Rs 1000 lifetime)** | Needs a payment gateway account (JazzCash, Easypaisa, or a card processor like Stripe) plus a server that verifies each payment before unlocking the app. |
| **Admin panel that generates activation codes and reactivates a user's app remotely** | Needs a server + database to store users, codes, and active/expired status, and an API the app calls to check activation. |
| **"Real AI" voice parsing (LLM-based)** | Any AI API key must live on a server — putting it in the app's code would let anyone steal and misuse it. The improved rule-based Urdu/English parser in this version is the safe alternative for a purely client-side app. |

If you want these, the realistic path is:
1. A small backend (e.g. Node.js/Express or similar) with a database,
   hosted somewhere like Render, Railway, or a VPS.
2. Google OAuth configured against that backend's domain.
3. A payment gateway account (JazzCash/Easypaisa Merchant, or Stripe)
   integrated with that backend.
4. A simple admin web page (protected by your own login) that talks to
   the same backend to generate/revoke activation codes.
5. The app (this file) updated to call that backend instead of storing
   everything only in localStorage.

I can help design and write that backend and admin panel as a next
step — just let me know which piece to start with.
