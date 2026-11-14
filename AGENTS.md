# AGENTS.md

## Project overview

**Trafo Bobbin Maker** is a client-side web app for parametric design of a transformer coil bobbin. The user sets core, frame, terminal and fastener dimensions; the app renders dimensioned SVG drawings of three parts (side wall, horizontal insert, vertical insert) and exports true-scale DXF cut contours (1:1, millimeters) for laser cutting or milling.

- No build step, no bundler, no dependencies, no test framework — plain HTML/CSS/JS served as static files (deployed on GitHub Pages at https://mcfly722.github.io/trafo-bobbin-maker).
- To run locally, serve the repo root with any static server (e.g. `npx serve .` or `python -m http.server`) and open `index.html`. A plain `file://` open also works.
- License: GPL-3.0.

## File layout

- `index.html` — page markup and the `<script>` load order (see below).
- `app.js` — all application logic: the `PARAMS` registry, form generation, parameter validation (`readValues()`), URL state sync, SVG drawing rendering (`renderPartSvg`, `renderDimension`), pan/zoom, and DXF generation (`generateDxf`).
- `defaults.js` — `BobbinDefaults`: default value for every parameter key.
- `i18n.js` — `BobbinI18n`: `ru`/`en` locale dictionaries plus `format()` for `{placeholder}` substitution. Every user-facing string lives here.
- `templates/geometry.js` — `BobbinGeometry`: shared geometry helpers (adaptive arc segmentation, filleted polygons, contour offset for the cutter toolpath, splitting contours around holding tabs).
- `templates/sidewall.js`, `templates/horizontal.js`, `templates/vertical.js` — one part template each, registered as `BobbinPartTemplates.<key>`.
- `original/` — reference material (scans/photos of the original handmade bobbin); not used by the app. Do not modify.
- `README.md` / `README.ru.md` — user docs in EN/RU (keep both in sync). `CHANGELOG.md` — release notes in English.

## Architecture and conventions

- **Globals via IIFE**: every JS file is `(function (global) { ... })(globalThis)` and exposes a single `Bobbin*` global. There are no modules or imports; load order in `index.html` matters: `i18n.js` → `defaults.js` → `templates/geometry.js` → part templates → `app.js`.
- **Units**: everything is millimeters. Coordinates are part-local, origin at the part center, Y up (flipped to screen coordinates by `screenPoint()` in `app.js`).
- **Part model contract**: each template function `(values, formatNumber, strings)` returns `{ key, title, subtitle, geometry, dimensions }`. `geometry` contains `contours` (index 0 is the outer contour, the rest are holes — this ordering matters for toolpath offset direction in `buildPartModels()`), `circles` (round holes), `tabs` (holding-tab positions per contour), optional `referenceContours` (dashed overlays), and `viewBounds`.
- **Derived values**: tube dimensions are derived from core parameters inside `readValues()` (`TubeRibbonWidth = CoreWidth`, `TubeSlotWidth = TubeLength / 3`, etc.) — templates consume these, not raw core keys alone.
- **Validation** lives entirely in `readValues()` in `app.js`; it returns `{ errors }` or `{ values }`. Each error lists the parameter `keys` it belongs to and references an `error.*` i18n string.
- **URL is the state**: `updateAddress()` writes non-default parameter values to the query string; `loadAddressParameters()` restores them, including legacy keys via `LEGACY_KEYS` / `LEGACY_KEYS_REVERSE_LOOKUP`. When renaming a parameter, keep the old key working through these maps.
- **Toolpath vs. part contour**: `buildPartModels()` offsets contours by the cutter radius (`BobbinGeometry.offsetContourPoints`) and splits them around holding tabs (`splitContourWithTabs`). The export-mode toggle decides whether DXF export uses part contours or cutter toolpaths; the selected one is drawn red, the other blue.
- **DXF export**: handwritten DXF in two versions — AC1015 (with handles/subclass markers) and AC1009/R12 (max compatibility, classic `POLYLINE`/`VERTEX`/`SEQEND`, no `LWPOLYLINE`). Both declare millimeter units and hairline/zero lineweight for CorelDraw compatibility. Line endings are CRLF.
- **Arc fidelity**: always approximate arcs with `BobbinGeometry.arcSegmentsForRadius()` (adaptive chord count, ≤0.0015 mm sagitta) instead of a fixed segment count.

## Adding or renaming a parameter

Touch all of these (they are easy to forget):

1. `PARAMS` in `app.js` (key, group, min, step) and validation rules in `readValues()`.
2. `defaults.js` — default value.
3. `i18n.js` — `param.<Key>` label **and** any new `error.*` text in **both** `ru` and `en`.
4. Templates in `templates/` that consume the value, plus `parameterKeys` / `primaryParameterKeys` on the affected dimensions (this drives hover/focus highlighting).
5. If renaming: add old → new mapping to `LEGACY_KEYS` in `app.js` so shared URLs keep working.
6. `README.ru.md`/`README.md` parameter docs if present, and a `CHANGELOG.md` entry.

## Verification

There are no automated tests. Verify changes manually in the browser: check all three drawings render, validation errors appear for out-of-range input, the URL updates and restores state, both languages work, and DXF export (both AC1015 and AC1009, both contour and toolpath modes) opens in a CAD viewer.

## Style notes

- Vanilla JS, no frameworks; match the existing IIFE pattern and naming (`camelCase` functions, `Bobbin*` globals, parameter keys in `PascalCase`).
- Keep comments minimal; the code and git history should speak for themselves.
- User-facing changes get an entry in `CHANGELOG.md`; bump the version badge in `README.md` on release.
