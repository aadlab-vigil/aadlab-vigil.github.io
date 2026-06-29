# aadlab-vigil.github.io

Marketing and support site for **AADLab Vigil**, an independent training simulator
for the Vigil 2 Cuatro Automatic Activation Device (AAD).

Static site (no build step). Deployed to GitHub Pages from `main` via
`.github/workflows/pages.yml`.

## Pages
- `index.html` — landing page
- `support.html` — support + FAQ (served at `/support`)
- `privacy.html` — privacy policy (served at `/privacy`)

## Local preview
Open `index.html` in a browser, or run a static server:

```
python3 -m http.server
```

## Notes
- Responsive: phone, tablet, and desktop (fluid type + breakpoints in `styles.css`).
- No data collection, no third-party scripts.
- Add App Store / Play screenshots under `assets/screenshots/` to enrich the page.

AADLab Vigil is not affiliated with AAD nv/sa (Advanced Aerospace Designs).
Vigil and Vigil Cuatro are registered trademarks of AAD nv/sa.
