# Marrow Diff

A toddler bone marrow game, built as an offline-capable PWA (React + TypeScript + Vite).
Live at https://gmchen.github.io/marrow-diff/ (published by GitHub Actions on each push to `main`).

## Games

- **Count** (default): find every cell of one type at a time, building a differential.
- **Identify**: tap a cell to see its name.
- **Differentiate**: tap a cell to mature it from blast toward neutrophil.

Parent controls: press and hold the faint gear for about a second to switch game, set the speed, start or
replay a biopsy, and check that the app is saved for offline use.

Cell artwork is split from `src/art/granulopoiesis_v4.2_*.svg` into `src/cells/` by `tools/extract_cells.py`.

## Run it

Needs Node.js LTS. On Windows, keep the repo out of Box: Box Drive corrupts `node_modules`.

```
npm install
npm run dev
```

Vite prints a `Network:` address for trying it on a phone or iPad on the same Wi-Fi. Offline use does not
work from that address; it needs the HTTPS site.

## Install on the iPad

Open the live site in Safari, then Share, then Add to Home Screen. Open it once while online, check that
the parent panel says it is ready for offline use, then test in Airplane Mode. To keep a child inside the
app, use Guided Access (Settings, Accessibility).

## Cases (editable data)

Each biopsy starts with a one-line clinical history (tap the "Examine bone marrow" button to
continue), then shows the marrow with the diagnosis, cellularity and a morphology cue pinned at the top.
The cases come from two CSV files you can edit in Excel, in `src/data/`:

- `marrow_scenarios.csv` — one row per diagnosis: draw weight, age and cellularity ranges, the relative
  weight of each of the six stages, a morphology note. Optional columns: `cellularity_from_age` (TRUE =
  cellularity follows age, for normal marrow) and `blast_pct_min/max/step` (draws the blast share
  separately from cellularity, as for AML).
- `marrow_vignettes.csv` — one row per clinical one-liner, tied to a `scenario_id`, with optional age
  limits. `{age}` in the text is replaced with the generated age.

Save as CSV from Excel (not .xlsx). The files are checked when the app loads: bad rows are skipped and
listed in the browser console as `[case library] ...`. The stage percentages are illustrative, not a full
marrow differential. A seed always reproduces the same case, vignette and layout.

## Copyright

© 2026 Gregory Chen. All rights reserved.

This repository is public so the app can be hosted on GitHub Pages. It is not open source: no license is
granted to copy, modify or redistribute the code, the original cell artwork (`src/art/`
and `src/cells/`), or the case library (`src/data/`). See `NOTICE`.
