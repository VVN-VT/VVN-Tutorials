# Plan: From Satellite Images to Interactive Maps with Python

A VVN tutorial, written and produced with an AI assistant. This file is the plan it was made from. The tutorial links to it from "A Note to Our Readers".

## 1. Goal

Take a reader who already has a satellite-derived image (see the data-access tutorial) to a readable, interactive map in Python with geemap: categories, colors, a legend, change over time, a slider and a dropdown. The running example is Virginia land cover, but the principles apply to other satellite datasets.

## 2. Audience and tone

Graduate students, analysts and extension staff who can run a Jupyter notebook but are new to satellite data. Descriptive and plain: say what a step is for before showing code. Follow the VVN tutoring format: a short opening that says what the reader will be able to do, numbered steps, code the reader can copy, and a closing list of links.

## 3. Structure

Section 2 teaches how to create a map; section 3 teaches how to communicate information through it.

| Order | Section | What the reader gets |
| --- | --- | --- |
| 1 | Header | Title, subtitle, byline and "A Note to Our Readers" (what VVN is, how to report problems, a link to the notebook, how AI was used, a link to this plan) |
| 2 | Watch the video | A short narrated walkthrough of the five steps, shown before any other content, with English captions |
| 3 | What makes a good map? | The goal of a map, and a clickable "Workflow at a glance" figure that links to every step |
| 4 | 1. Prepare satellite data in Python | Connect to Earth Engine, define the study area, and select the image for one year |
| 5 | 2. Turn pixel values into meaningful map colors | Step A: pick a sequential, diverging or categorical scheme. Step B: group the original pixel values (a code table and the `remap` code). Step C: apply the colors, display the map and see the plain result |
| 6 | 3. Make your map easy to read and interpret | A before-and-after of the same map, the five elements (title, legend, basemap, source and resolution, accessibility), the code that adds them, and general rules for a clear map |
| 7 | 4. Visualize change over time | Compare years on the same valid coverage and show new development by intensity |
| 8 | 5. Add interactive controls | A time slider, a class dropdown, and a play control |
| 9 | Closing | What comes next, a link to the data-access tutorial, and further reading |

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
