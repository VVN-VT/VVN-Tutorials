# Plan: How to Access Satellite Data with Google Earth Engine and Python

Tutorial 1 of 2 in the VVN satellite-data series. Written and produced with an AI assistant;
this file is the plan it worked from, and the page links to it from its Author's note (published in the VVN-Tutorials repository).

## Goal

Take a reader who has never used Google Earth Engine from "satellite imagery is huge" to a saved GeoTIFF or CSV, using Virginia land cover 1985-2025 (Annual NLCD) as the running example.

## Audience and tone

Graduate students, analysts and extension staff who can run a Jupyter notebook but are new to
satellite data. Follow the VVN tutoring format (see `vvn/static/resource/tutoring/articles/`): a
short opening that says what the reader will be able to do, numbered steps, code the reader can
copy, and a closing list of links. Descriptive and plain; say what a step is for before showing code.

## Page order

1. Header: title, subtitle, byline, **Author's note** (AI-assistance disclosure, links to this plan).
2. **The video, before any other post content.**
3. Body: From satellite imagery to usable data · 1. Connect Python to Earth Engine · 2. Define your study area · 3. Find the right satellite dataset · 4. Select the locations, years and bands · 5. Save the image or data.
4. Closing note with "what comes next" and reference links.

## Video

Narrated walkthrough, ~1.5 minutes, 1920x1080: cover, workflow overview, one slide per step with the
code and figure, closing slide pointing to VVN Insights and the VVN Dashboard. The page ships the
**original recording** (`assets/videos/` is a copy of `references/reference/`).

`scripts/make_workflow_walkthrough.py` can re-cut it with a spoken, highlighted walkthrough of the
workflow slide; that version was tried and set aside, so the script is not part of the current build.

## Build

```
python scripts/build_tutorial_html.py         # page   -> access_satellite_data.html, maps/screenshots -> assets/
```

`make_workflow_walkthrough.py` needs `imageio-ffmpeg numpy pillow` and macOS `say`;
`build_tutorial_html.py` is standard library only. Both read `references/reference/` and never modify it.

## Data

None. The only data the page shows is one map image (`assets/maps/cover_2025_all.png`); the code in the tutorial reads from Earth Engine, not from files here.

## Checks before publishing

- Video plays in Chrome with sound; the new walkthrough lines land between "Let's use Virginia land
  cover" and the first step slide.
- Page: video appears first; Author's note opens; copy buttons work; workflow buttons update their text;
  links to Part 2 (`../02_make_maps/`) resolve.
- Code in the page matches the code shown in the video (see MEMORY_LOG for known differences).

## Site registration (when it goes on the VVN site)

Add an entry to `vvn/client/src/pages/tutoring/articles.js` and copy this folder's `access_satellite_data.html`
and `assets/` to `static/resource/tutoring/articles/` (the page refers to `assets/` by relative
path). Part links point at `../02_make_maps/...` here; on the site both pages sit side by side,
so change them to the sibling file name. Bump `date`/`rev` so browsers drop the cached copy.
