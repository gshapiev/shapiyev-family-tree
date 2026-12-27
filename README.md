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
