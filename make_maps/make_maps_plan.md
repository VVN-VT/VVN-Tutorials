# Plan: From Satellite Images to Interactive Maps with Python

A VVN satellite-data tutorial. Written and produced with an AI assistant;
this file is the plan it worked from, and the page links to it from its Note to Our Readers (published in the VVN-Tutorials repository).

## Goal

Take a reader who already has a satellite-derived image (see the data-access tutorial) to a readable, interactive map in Python with geemap: categories, colors, legend, change over time, slider and dropdown. Same example: Virginia land cover.

## Audience and tone

Graduate students, analysts and extension staff who can run a Jupyter notebook but are new to
satellite data. Follow the VVN tutoring format (see `vvn/static/resource/tutoring/articles/`): a
short opening that says what the reader will be able to do, numbered steps, code the reader can
copy, and a closing list of links. Descriptive and plain; say what a step is for before showing code.

## Page order

1. Header: title, subtitle, byline, **Note to Our Readers** (AI-assistance disclosure, links to this plan).
2. **The video, before any other post content.**
3. Body: What makes a good map? · 1. Prepare satellite data in Python · 2. Choose what to show and how to color it · 3. Give the map a clear title and legend · 4. Map change over time · 5. Make the map interactive.
4. Closing note with "what comes next" and reference links.

## Video

Narrated walkthrough, ~1.5 minutes, 1920x1080: cover, workflow overview, one slide per step with the
code and figure, closing slide pointing to VVN Insights and the VVN Dashboard. The page ships the
**original recording** (`assets/videos/` is a copy of `references/reference/`).

`scripts/make_workflow_walkthrough.py` can re-cut it with a spoken, highlighted walkthrough of the
workflow slide; that version was tried and set aside, so the script is not part of the current build.

## Build

```
python scripts/build_tutorial_html.py         # page   -> make_interactive_maps.html, maps/screenshots -> assets/
```

`make_workflow_walkthrough.py` needs `imageio-ffmpeg numpy pillow` and macOS `say`;
`build_tutorial_html.py` is standard library only. Both read `references/reference/` and never modify it.

## Data

`virginia_land_cover_area_by_year.csv` (acres per land-cover group, 9 years) and `virginia_new_development_by_intensity.csv` (cumulative newly developed acres by intensity class). Both were embedded as JSON in the combined source page; `build_tutorial_html.py` writes them out as CSV.

## Checks before publishing

- Video plays in Chrome with sound; the new walkthrough lines land between "Let's use Virginia land
  cover" and the first step slide.
- Page: video appears first; Note to Our Readers opens; copy buttons work; workflow buttons update their text;
  the link to the data-access tutorial (`../01_access_satellite_data/`) resolves.
- Code in the page matches the code shown in the video (see MEMORY_LOG for known differences).

## Site registration (when it goes on the VVN site)

Add an entry to `vvn/client/src/pages/tutoring/articles.js` and copy this folder's `make_interactive_maps.html`
and `assets/` to `static/resource/tutoring/articles/` (the page refers to `assets/` by relative
path). Links between the tutorials point at `../01_access_satellite_data/...` here; on the site both pages sit side by side,
so change them to the sibling file name. Bump `date`/`rev` so browsers drop the cached copy.

## Revisions (2026-12-30)

- No series numbers in the text: the pages refer to the other tutorial by what it covers, not "Part 1/Part 2".
- The video has English captions (`assets/captions/*.vtt`, on by default). They were transcribed from the
  audio and corrected by hand (geemap). The narration around 17 to 25 s about centering the map is hard to
  make out, so the caption says only "Center it on Virginia".
- The "Author's note" is now "A Note to Our Readers", built like the insight pages' note box (what VVN is, how to report problems,
  how AI was used) with links to this plan and to the notebook.
- Added `make_maps.ipynb`, a template that follows the tutorial's workflow with placeholders (project ID, dataset, dates, band, study area,
  bucket / classes and colors) and a check that lists any placeholder left unfilled. It lives in `assets/notebooks/`
  and in this repository folder; the note links to the repository copy, which GitHub renders.
- The VVN Land Cover Insight is no longer mentioned in the text; the closing points to the VVN Land Cover Dashboard only.
