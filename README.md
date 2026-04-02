# GlucoLog — Diabetes Management App

A full-featured Progressive Web App (PWA) for Type 1 and Type 2 diabetes management.
Built as a single-file HTML app — no backend, no account required. All data stays on your device.

---

## Features

| Feature | Description |
|---|---|
| **Bolus calculator** | Auto-calculates dose from BGL, carbs, ICR and ISF |
| **IOB tracker** | Active insulin on board with decay model |
| **AI food scan** | Photo → food detection → carb estimate (Claude vision API) |
| **Barcode lookup** | Scan or enter barcode → full AU/NZ nutrition panel |
| **Food database** | Searchable AU foods, per serve + per 100g |
| **ICR estimator** | Learns your true carb ratio from pre/post BGL outcomes |
| **BGL trend graphs** | 7/14/30 day charts with time-in-range breakdown |
| **HbA1c estimator** | Running estimate from your logged readings |
| **Hypo/hyper logging** | Event type, severity, symptoms, rescue carbs |
| **History browser** | Full log with date filter, entry type filter, delete |
| **Pump mode** | Toggle removes long-acting insulin, enables basal rate |
| **Multiple profiles** | Default, Exercise, Sick day etc. |
| **Export CSV** | Open in Excel / Google Sheets / Numbers |
| **Export PDF** | Formatted report for your endocrinologist |
| **Offline support** | Service worker caches app shell — works without internet |
| **PWA installable** | Installs on Android home screen like a native app |

---

## Default therapy settings (NovoRapid)

| Setting | Default | Description |
|---|---|---|
| ICR | 1:10 | Grams of carbs per unit |
| ISF | 2.5 mmol/L | BGL drop per unit |
| BG target | 5.5 mmol/L | Correction aim point |
| DIA | 4.0 hours | Duration of insulin action |
| Basal | 18.0 u/day | Long-acting daily dose |
| Low alert | 3.9 mmol/L | Hypo threshold |
| High alert | 10.0 mmol/L | Hyper threshold |

All settings adjustable in the Settings tab. Persists across sessions.

---

## Getting it on your phone

### Method 1 — Direct (no server needed)
1. Transfer `glucolog/` folder to your Android phone
2. Open `index.html` in Chrome
3. Tap ⋮ menu → **Add to Home Screen**
4. GlucoLog installs as a standalone app with its own icon

### Method 2 — Deploy to Netlify (recommended, free)
1. Go to [netlify.com](https://netlify.com) and sign up (free)
2. Drag the entire `glucolog/` folder onto the Netlify dashboard
3. You get a URL like `https://glucolog-abc123.netlify.app`
4. Open that URL in Chrome on Android → Add to Home Screen

### Method 3 — PWABuilder APK (for sideloading)
1. Deploy to Netlify (Method 2)
2. Go to [pwabuilder.com](https://pwabuilder.com)
3. Paste your Netlify URL → click Start
4. Choose Android → Download package
5. The `.apk` file can be sideloaded onto any Android device

### Method 4 — Play Store (Bubblewrap)
```bash
npm install -g @bubblewrap/cli
mkdir twa && cd twa
bubblewrap init --manifest https://YOUR-NETLIFY-URL/manifest.json
bubblewrap build
# Generates app-release-signed.apk + .aab for Play Store
```

---

## Play Store submission checklist

- [ ] App signed with keystore (Bubblewrap generates this)
- [ ] Privacy policy URL — use [freeprivacypolicy.com](https://freeprivacypolicy.com) (required for health apps)
- [ ] Data safety form in Play Console — declare local storage only, no data sent to third parties
- [ ] Health app content rating — complete the IARC questionnaire
- [ ] Screenshots — minimum 2 phone screenshots (1080×1920px)
- [ ] Feature graphic — 1024×500px
- [ ] Short description (80 chars max): *"Bolus logging, AI food scanning & smart ICR estimator for diabetes management"*
- [ ] Target API level 34+ (Bubblewrap handles this)

---

## File structure

```
glucolog/
├── index.html        ← Entire app (HTML + CSS + JS, ~110KB)
├── manifest.json     ← PWA manifest (name, icons, shortcuts)
├── sw.js             ← Service worker (offline caching)
├── README.md         ← This file
└── icons/
    ├── icon-192.png  ← App icon (home screen, notifications)
    ├── icon-512.png  ← App icon (splash screen, Play Store)
    ├── favicon.png   ← Browser tab icon
    └── splash.png    ← Splash screen background
```

---

## Customising default settings

Open `index.html` and find `const DEF_SETTINGS` near the top of the `<script>` block:

```js
const DEF_SETTINGS = {
  icr: 10,        // Carb ratio — grams per unit
  isf: 2.5,       // Sensitivity — mmol/L drop per unit
  target: 5.5,    // BG correction target (mmol/L)
  dia: 4.0,       // Duration of insulin action (hours)
  basal: 18.0,    // Long-acting daily dose (units)
  bgLow: 3.9,     // Low alert threshold (mmol/L)
  bgHigh: 10.0,   // High alert threshold (mmol/L)
  pumpMode: false, // Enable pump mode (hides basal injection fields)
  pumpRate: 0.85,  // Pump basal rate (units/hour)
  pumpBrand: ''    // Pump brand name
};
```

---

## Data & privacy

- **All data stored locally** on your device in `localStorage`
- **No account required**, no sign-in, no cloud sync
- **AI food scan** sends the photo to Anthropic's API — no other data is transmitted
- **Barcode lookup** queries the Open Food Facts public database
- Clearing browser data / app storage will erase your logs — use Export CSV regularly to back up

---

## Medical disclaimer

GlucoLog is a personal logging and decision-support tool. It does **not** provide medical advice, diagnosis or treatment. Always consult your endocrinologist or diabetes educator before making changes to insulin doses, carb ratios, or therapy settings. Never use this app as a substitute for professional medical care.

---

## Tech stack

- Vanilla HTML5 / CSS3 / JavaScript (ES2020) — zero dependencies
- Claude Sonnet API for AI food photo analysis
- Open Food Facts API for barcode/product lookup
- Web App Manifest + Service Worker for PWA/offline support
- localStorage for all data persistence

