# Dunroys Trading

One codebase for the Dunroys Trading website and Android (Play Store) app.

## Homepage options
- **Currencies Exchange** — Kenya (1 QAR = 36.20 KES), Uganda (1 QAR = 1,200 UGX), Tanzania (1 QAR = 720 TZS); delivery 15/25/35 QAR, 100 QAR net minimum, orders via WhatsApp +974 3130 9960.
- **Finances** — loan applications and investment enquiries.
- **Partnerships** — business partnership enquiries.

## Website
Hosted with GitHub Pages from the `main` branch: https://dunroystrading.github.io/Dunroys/

## Android app (Play Store)
The same web code is packaged for Android with Capacitor (`capacitor.config.json`, app id `com.dunroystrading.app`). Build steps are in `docs/play-store.md`.

## Files
- `index.html` — the whole app/website (homepage, exchange, finances, partnerships)
- `manifest.webmanifest`, `sw.js` — installable web app (PWA)
- `capacitor.config.json` — Android packaging config
- `privacy.html` — privacy policy page for the Play Store listing
