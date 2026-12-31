# Plan: How to Access Satellite Data with Google Earth Engine and Python

A VVN tutorial, written and produced with an AI assistant. This file is the plan it was made from. The tutorial links to it from "A Note to Our Readers".

## 1. Goal

Take a reader who has never used Google Earth Engine from "satellite imagery is huge" to a saved GeoTIFF or CSV. The running example is annual land cover from 1985 to 2025 (Annual NLCD), but every step works for other satellite datasets.

## 2. Audience and tone

Graduate students, analysts and extension staff who can run a Jupyter notebook but are new to satellite data. Descriptive and plain: say what a step is for before showing code. Follow the VVN tutoring format: a short opening that says what the reader will be able to do, numbered steps, code the reader can copy, and a closing list of links.

## 3. Structure

| Order | Section | What the reader gets |
| --- | --- | --- |
| 1 | Header | Title, subtitle, byline and "A Note to Our Readers" (what VVN is, how to report problems, a link to the notebook, how AI was used, a link to this plan) |
| 2 | Watch the video | A short narrated walkthrough of the whole workflow, shown before any other content, with English captions |
| 3 | From satellite imagery to usable data | Why satellite data needs a workflow, and a clickable "Workflow at a glance" figure that links to every step |
| 4 | 1. Connect Python to Earth Engine | Create and register a Google Cloud project, install the API, authenticate and initialize |
| 5 | 2. Define your study area | A bounding box, a buffered point, or your own polygons |
| 6 | 3. Find the right satellite dataset | Search the Earth Engine Data Catalog, read a catalog entry, load a collection by its ID |
| 7 | 4. Select the locations, years and bands | Filter by location and date, check the result, choose a band and clip to the study area |
| 8 | 5. Save the image or data | A GeoTIFF to Google Cloud Storage for large areas, a direct GeoTIFF download for small areas, or a CSV of sampled pixels |
| 9 | Closing | What comes next, links to the VVN Land Cover Insight and Dashboard to see the data applied, a link to the maps tutorial, and further reading |

## 4. Video

Narrated, about 1 to 1.5 minutes, 1920x1080: cover, workflow overview, one slide per step with the code and figure, and a closing slide. The page plays `assets/videos/` with captions from `assets/captions/` (WebVTT, on by default).

## 5. Notebook

`access_satellite_data.ipynb` follows the same five steps. All project-specific values (project ID, dataset, dates, band, study area, bucket, output name) sit in one "Your settings" cell, and a check lists any value that has not been filled in. It is stored in `assets/notebooks/` and in this repository folder, which is where the note links.

## 6. Assets and data

- `assets/videos`, `assets/captions`, `assets/images` (setup and Data Catalog screenshots, poster), `assets/maps` (study-area map), `assets/fonts`, `assets/notebooks`.
- No tabular data. The code reads from Earth Engine and writes files only when the reader exports them.

## 7. Build

```
python3 -I scripts/build_tutorial_html.py   # page and extracted images
python3 -I scripts/make_notebook.py         # notebook
```

Both scripts use only the Python standard library and read from `references/reference/` without changing it.

## 8. Checks before publishing

- The video plays and its captions match the narration.
- The video appears first; "A Note to Our Readers" opens and its links resolve; copy buttons work; the workflow figure reaches every step.
- Links to the maps tutorial, the Earth Engine pages and the dashboard resolve.
- Every code block runs against Earth Engine with a registered project.
