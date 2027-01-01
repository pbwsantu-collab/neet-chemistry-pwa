# NEET Chemistry 180 PWA

Offline Progressive Web App for NEET Chemistry practice.

- **400 practice papers** (4 categories × 100)
- **180 questions** per paper
- **180-minute timer**
- NEET marking: **+4** correct, **−1** wrong
- Works completely offline after first load
- Installable on phone & desktop

## Categories
1. Mixed chemistry
2. IUPAC naming
3. Isomerism
4. Structures with diagrams

## How to run

```bash
npx serve .
# or
python -m http.server 8080
```

Open the URL → Install / Add to Home Screen.

## Files
- `index.html` – shell + styles
- `app.js` – question bank + quiz engine
- `sw.js` – service worker
- `manifest.webmanifest` – PWA manifest
- SVG icons

Repo: https://github.com/pbwsantu-collab/neet-chemistry-pwa
