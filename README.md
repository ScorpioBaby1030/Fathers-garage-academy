# Father's Garage | ASC Automotive Academy

This repository contains the current working educational web app configured as a Progressive Web App.

## Included
- `index.html` — existing interactive academy application
- `manifest.json` — PWA name, icons, colors, and standalone display settings
- `service-worker.js` — offline app-shell caching
- `assets/icons/` — 192px and 512px app icons
- `docs/` — architecture, roadmap, and safety notes

## Publish on GitHub Pages
1. Upload the **contents** of this folder to the root of `fathers-garage-academy`.
2. Open repository **Settings → Pages**.
3. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and Save.
4. Open the generated HTTPS Pages URL in Chrome on Android.
5. Use Chrome's menu to install the app.

## Honest feature boundary
The current app has working navigation, lessons, browser-saved progress, manual clutch/throttle controls, torque-converter demonstrations, and a business break-even calculator. It is an early functional academy build, not a complete 3D repair simulator. Vehicle-specific service procedures and specifications must be verified for the exact vehicle. Academy study cannot award ASE credentials; only ASE can award its certifications.
