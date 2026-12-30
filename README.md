# Pawukon Kita — Practical Javanese Calendar & Primbon

A lightweight web app for the Javanese calendar, weton, neptu, and death-anniversary commemorations. No framework, no backend, no ads. Runs entirely in the browser (client-side).

## Features
- **Javanese Calendar** (`#/kalender`): Gregorian ⇄ Javanese monthly calendar with each day's weton, nogo dino/joyo dino, nogo year, holidays, detail panel, copy summary, jump to date.
- **Weton & Neptu** (`#/weton`): calculate weton & neptu from a Gregorian date, before/after Maghrib option, next wetonan (35-day selapan cycle).
- **Death Anniversary** (`#/wafat`): calculate 3/7/40/100/1000-day commemorations, eve of the observance, countdown, print, `.ics` download, additional counts (pendak 1 & 2).
- **Reference Data** (`#/data`): full contents of the source Excel (neptu, nogo, windu, 12-word sandi, commemoration formulas, sources).
- **About** (`#/tentang`): terminology, Sultan Agungan vs Aboge modes, full disclaimer, sources.

## Stack
Pure HTML + CSS + JavaScript (ES2020, ES Modules). No framework, no bundler, no npm build, no required CDN.

All date arithmetic uses **integer JDN (Julian Day Number)** (not `Date`) to avoid timezone/DST bugs.

## Repository Structure
```
/index.html              SPA shell, hash router
.nojekyll
README.md
LICENSE
css/tokens.css, base.css, layout.css, pages.css
js/main.js               router + page registry
js/core/julian.js, kalenderJawa.js, weton.js, wafat.js   pure calculations (DOM-free)
js/data/neptu.js, nogo.js, windu.js, sandiBulan.js, hariBesar.js
js/ui/kalender.js, weton.js, wafat.js, data.js, tentang.js
js/util/dom.js, format.js, state.js
tests/index.html, tests/vectors.js
assets/favicon.svg
```

## Running Locally

ES Modules do not work over `file://`. Run a static server:

```bash
cd kalender-jowo
python3 -m http.server 8080
```

Open `http://localhost:8080/`.

## Deploy to GitHub Pages

1. Push to the `main` branch.
2. In repo Settings → Pages, select source branch `main`, root `/`.
3. The app will be available at `https://<user>.github.io/<repo>/`.
4. Since all paths are relative (`./js/main.js`, `./css/...`), it is safe under the `/<repo>/` subpath.

Make sure `.nojekyll` exists at the root (so GitHub Pages does not run Jekyll processing).

## Implementation Decisions

- The **matchmaking feature was removed** (disabled in this release) as requested.
- Data is stored as `.js` modules with `export` (not `.json` via fetch) to avoid race/CORS issues.
- Default calendar mode: **Sultan Agungan** (automatically switches kurup Aboge → Asapon → Anenhing). Aboge is available via a toggle.
- Preference storage (theme, calendar mode) uses `localStorage` with `try/catch` (ignored on failure, e.g. private mode).
- Dates outside 1900–2100 are handled with a friendly message rather than an error.
- No `eval`, no `innerHTML` with user input (`textContent` / `h()` helper).

## Adding Features / Data

### Add a new page
1. Create `js/ui/<name>.js` exporting `render(root, params)`.
2. Register it in `routes` in `js/main.js`:
   ```js
   const routes = {
     '#/kalender': renderKalender,
     '#/<name>': render<Nama>,
     // ...
   };
   ```
3. (Optional) Add navigation in `index.html` and `css/layout.css`.

### Add data
Edit the modules in `js/data/*.js` (export constants). No fetch needed.

### Add test vectors
Add to `tests/vectors.js`, then open `tests/index.html`.

## Definition of Done
- All §9 tests PASS in `tests/index.html`.
- All pages work with no console errors and no external network requests.
- Mobile Lighthouse: Performance ≥ 95, Accessibility ≥ 95, Best Practices ≥ 95, SEO ≥ 90.
- 360px viewport with no horizontal scrolling.
- Initial assets (excluding images) < 150 KB gzipped.
- GitHub Pages deployment under `/<repo>/` subpath with no broken links.

## Disclaimer
Primbon is cultural heritage, not scientific certainty. See the `#/tentang` page for the full disclaimer.
