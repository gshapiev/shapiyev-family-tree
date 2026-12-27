# Shapiyev Family Genealogy / Генеалогия семьи Шапиевых

Bilingual (English / Русский) family genealogy site: relationship diagram, family tree, WWII archival transcripts, Dagestan and Kuznetsy dossiers, DNA matches, and archive photos.

Live site: https://gshapiev.github.io/shapiyev-family-tree/

## Contents

- `index.html` — page shell, language-independent loader
- `app.js` — the genealogy page itself
- `runtime.js` — page component runtime (React), bundled locally
- `leaflet.js`, `leaflet.css`, `images/` — Leaflet 1.9.4, bundled locally, used by the ancestral geography map
- `assets/` — all 20 photos and archive scans
- `.nojekyll` — serve files as-is

Everything the page needs is served from this repository. The only outside requests are the map background tiles from OpenStreetMap (`tile.openstreetmap.org`); if those cannot load, the map still shows its pins. Other external links are citations that open only when clicked.

## Photo and scan archive / Архив фотографий и сканов

- `assets/` — the 20 images shown on the page
- `photos/` — family photos and portraits collected for the research (including originals of page composites), with `photos/README.md`
- `scans/wwii/` — 25 WWII (ЦАМО) award, loss and burial scans
- `scans/yandex/` — Yandex Archive scans: Kuznetsy Nikeshov/Nikishov registers, Orekhovo 1907–1917 Fedulov records, Zimenki 1917; `scans/yandex/dagestan/` — Dagestan newspaper scans; see `scans/yandex/README.md`
