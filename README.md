# The Hidden Kingdom of Ravana

> **Discover the Legends. Explore the Kingdom.**

A luxury cultural tourism and historical information website exploring Ravana-related landscapes and heritage sites across Sri Lanka—built in **English**, **Sinhala (සිංහල)**, and **Nepali (नेपाली)** with strict intellectual honesty separating documented archaeology, local Sinhala folklore, and Ramayana traditions.

## Features

- **9 Complete Pages**:
  1. `index.html` — Home showcase & three-lens methodology
  2. `history.html` — Filterable historiography timeline & myth-checking matrix
  3. `destinations.html` — Region-filterable & searchable 12-destination directory
  4. `destination.html?id=<slug>` — Dynamic individual destination dossiers (telemetry, 3-tier evidence breakdown, visitor etiquette, nearby trail stops)
  5. `map.html` — Interactive Sri Lanka SVG topographic map with zoom controls, trail overlays, and keyboard-accessible pins
  6. `guides.html` — Curated 3-day, 5-day, and 7-day itineraries + monsoon & Strict Nature Reserve advisories
  7. `gallery.html` — Category-filterable photo gallery with accessible keyboard lightbox
  8. `about.html` — Editorial charter & ecological stewardship mission
  9. `contact.html` — Validated inquiry form with static-friendly `mailto:` handoff & official Sri Lanka portal links
- **Working Trilingual Selector (`EN` · `සිං` · `ने`)**: Persists selection in `localStorage`, supports `?lang=en|si|ne`, updates `<html lang="...">`, and re-renders dynamic views instantaneously.
- **Luxury Dark Forest, Antique Gold & Charcoal Design**: Responsive mobile-first CSS tokens, `Cormorant Garamond` & `Plus Jakarta Sans` paired with `Noto Sans Sinhala` and `Noto Sans Devanagari`.
- **Zero-Build Static Architecture**: Optimized local photography (`960×720` / `1344×756` JPEGs), no runtime dependencies, works directly on GitHub Pages, local HTTP servers, or `file://`.

## Project Structure

```text
hidden-kingdom-of-ravana/
├── index.html
├── history.html
├── destinations.html
├── destination.html
├── map.html
├── guides.html
├── gallery.html
├── about.html
├── contact.html
├── robots.txt
├── sitemap.xml
├── .nojekyll
├── .github/workflows/deploy.yml
├── assets/
│   ├── favicon.svg
│   └── images/            # Optimized local Sri Lankan landscape photography
├── css/
│   ├── tokens.css         # Color palette, typography & semantic tier tokens
│   ├── base.css           # Reset, accessibility, containers & scroll reveals
│   ├── components.css     # Header, nav, language switcher, cards, footer
│   └── pages.css          # Hero, dossier, interactive map, gallery, contact
└── js/
    ├── i18n.js            # Language detection, storage & DOM translation engine
    ├── layout.js          # Shared header, mobile drawer, footer & card builder
    ├── data/
    │   ├── translations-en.js
    │   ├── translations-si.js
    │   ├── translations-ne.js
    │   ├── destinations.js
    │   ├── history-timeline.js
    │   └── itineraries.js
    └── pages/
        ├── home.js
        ├── history.js
        ├── destinations.js
        ├── destination-detail.js
        ├── map.js
        ├── guides.js
        ├── gallery.js
        └── contact.js
```

## Local Installation & Preview

No build tools or package installation are required. Clone or download the repository and preview using any static server (or open `index.html` directly in a browser):

```bash
git clone https://github.com/<your-username>/hidden-kingdom-of-ravana.git
cd hidden-kingdom-of-ravana

# Option 1: Python
python -m http.server 8080

# Option 2: Node.js
npx serve .
```

Then open `http://localhost:8080` in your browser.

## GitHub Pages Deployment

This repository includes `.nojekyll` and `.github/workflows/deploy.yml` for one-step GitHub Pages deployment:

1. Push the repository to GitHub on the `main` branch.
2. In your GitHub repository, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions** (or **Deploy from a branch** → `main` / `/ (root)`).
4. Update the `Sitemap:` URL in `robots.txt` to match your live GitHub Pages URL (`https://<your-username>.github.io/<repo-name>/sitemap.xml`).

## Epistemic & Cultural Note

All site dossiers explicitly separate:
- **Documented History & Archaeology** (e.g., Balangoda Mesolithic excavations, Brahmi inscriptions, 9th-century Ritigala *padhanaghara*, 5th-century Sigiriya).
- **Local Sinhala Folklore** (oral place-name legends across Uva and Knuckles).
- **Ramayana Traditions** (epic narratives and living South Asian pilgrimage circuits).
