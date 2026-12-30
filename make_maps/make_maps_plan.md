# Plan: From Satellite Images to Interactive Maps with Python

A VVN tutorial, written and produced with an AI assistant. This file is the plan it was made from. The tutorial links to it from "A Note to Our Readers".

## 1. Goal

Take a reader who already has a satellite-derived image (see the data-access tutorial) to a readable, interactive map in Python with geemap: categories, colors, a legend, change over time, a slider and a dropdown. The running example is Virginia land cover, but the principles apply to other satellite datasets.

## 2. Audience and tone

Graduate students, analysts and extension staff who can run a Jupyter notebook but are new to satellite data. Descriptive and plain: say what a step is for before showing code. Follow the VVN tutoring format: a short opening that says what the reader will be able to do, numbered steps, code the reader can copy, and a closing list of links.

## 3. Structure

The tutorial teaches general principles for mapping any satellite-derived dataset, with Virginia land cover as a running example. Each of the five steps follows the same pattern: **general principle**, then **land-cover example**, then **Python implementation**, then **result**. Section 2 teaches how to create a map; section 3 teaches how to communicate information through it.

| Order | Section | General principle | Land-cover example |
| --- | --- | --- | --- |
| 1 | Header | Title, subtitle, byline and "A Note to Our Readers" (what VVN is, how to report problems, a link to the notebook, how AI was used, a link to this plan) | |
| 2 | Watch the video | A short narrated walkthrough of the five steps, shown before any other content, with English captions | |
| 3 | What makes a good map? | Why a satellite map needs more than an image; a clickable "Workflow at a glance" figure | |
| 4 | 1. Prepare satellite data in Python | Decide the geographic area, the date or period, the variable or band, and how to handle data quality and missing observations | The 2025 Virginia land-cover image and how the four decisions apply to it |
| 5 | 2. Turn pixel values into meaningful map colors | Understand what pixel values represent; match the color scheme (sequential, diverging, categorical) to the data type; group classes only when it helps | The NLCD class table, the pixel grids, grouping 16 classes into seven, the palette and the plain map |
| 6 | 3. Make your map easy to read and interpret | Seven elements: title, legend, color, basemap, layout, source, accessibility | A before-and-after of the same map, and the code that adds the title, legend and source |
| 7 | 4. Visualize change over time | Endpoint change, temporal trend and cumulative change; four requirements for a fair comparison | Cumulative development since 1985, colored by intensity |
| 8 | 5. Add interactive controls | When to use a year slider, dropdown, layer toggle, tooltip, animation, and zoom and pan | The year slider and land-cover dropdown on the Virginia map |
| 9 | Closing | What comes next, a link to the data-access tutorial, and further reading | |

## 4. Video

Narrated, about 1.5 minutes, 1920x1080: cover, workflow overview, one slide per step with the code and figure, and a closing slide. The page plays `assets/videos/` with captions from `assets/captions/` (WebVTT, on by default).

## 5. Notebook

`make_maps.ipynb` follows the same five steps. All project-specific values (project ID, dataset, years, study area, class values, names and colors, target classes, legend title and source note) sit in one "Your settings" cell, and a check lists any value that has not been filled in. It is stored in `assets/notebooks/` and in this repository folder, which is where the note links.

## 6. Assets and data

- `assets/videos`, `assets/captions`, `assets/maps` (pre-rendered maps for the demos), `assets/fonts`, `assets/notebooks`.
- `datasets/virginia_land_cover_area_by_year.csv`: acres per land-cover group by year.
- `datasets/virginia_new_development_by_intensity.csv`: cumulative newly developed acres by intensity class.

## 7. Build

```
python3 -I scripts/build_tutorial_html.py   # page, extracted images and CSV files
python3 -I scripts/make_notebook.py         # notebook
```

Both scripts use only the Python standard library and read from `references/reference/` without changing it.

## 8. Checks before publishing

- The video plays and its captions match the narration.
- The video appears first; "A Note to Our Readers" opens and its links resolve; copy buttons work; the workflow figure reaches every step; the demos (year slider, class dropdown, play) respond.
- Links to the data-access tutorial, the geemap pages and the dashboard resolve.
- The code in the page matches the code in the video and in the notebook.
