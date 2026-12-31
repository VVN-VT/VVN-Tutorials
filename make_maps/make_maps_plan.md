# Plan: From Satellite Images to Interactive Maps with Python

A VVN tutorial, written and produced with an AI assistant. This file is the plan it was made from. The tutorial links to it from "A Note to Our Readers".

## 1. Goal

Take a reader who already has a satellite-derived image (see the data-access tutorial) to a readable, interactive map in Python with geemap: categories, colors, a legend, change over time, a slider and a dropdown. The running example is Virginia land cover, but the principles apply to other satellite datasets.

## 2. Audience and tone

Graduate students, analysts and extension staff who can run a Jupyter notebook but are new to satellite data. Descriptive and plain: say what a step is for before showing code. Follow the VVN tutoring format: a short opening that says what the reader will be able to do, numbered steps, code the reader can copy, and a closing list of links.

## 3. Structure

The tutorial reads as one walkthrough. It builds a single Virginia land-cover map from start to finish and explains the general principle behind each step in passing, so readers can reuse the workflow with other satellite datasets. Section headings name the action; there are no repeated sub-headings inside a section. Figure captions describe what the image shows. Explanatory tables are kept only where they carry technical information (the NLCD class table).

| Order | Section | What the reader does | Figure or demo |
| --- | --- | --- | --- |
| 1 | Header | Title, subtitle, byline and "A Note to Our Readers" (what VVN is, how to report problems, a link to the notebook, how AI was used, a link to this plan) | |
| 2 | Watch the video | A short narrated walkthrough of the five steps, shown before any other content, with English captions | Video |
| 3 | What makes a good map? | Why raw pixel values need a designed map; the five steps | "Workflow at a glance" |
| 4 | 1. Prepare satellite data in Python | Start from a question; choose the area, dataset and year; mask missing pixels | |
| 5 | 2. Turn pixel values into meaningful map colors | Match the color scheme to the data type; group the 16 NLCD classes into seven; define the palette; display the map on a light basemap | Sequential, diverging and categorical cards; NLCD class table; code-to-category pixel grids; the plain map |
| 6 | 3. Make your map easy to read and interpret | Add a title, legend and source, and keep colors consistent and accessible | The Virginia map with its title, legend and source |
| 7 | 4. Visualize change over time | Compare two dates, a trend or cumulative change; map cumulative development since 1985 | Three change types; interactive change map |
| 8 | 5. Add interactive controls | Add a year slider and a land-cover dropdown | Interactive map |
| 9 | Closing | Recap, links to the VVN Land Cover Insight and Dashboard, a link to the data-access tutorial, and further reading | |

Every map example carries the line "Source: USGS Annual NLCD. Original resolution: 30 m." and uses the same box (title, short description, map, legend). Under the finished maps (sections 3 to 5) a note invites readers to explore more maps like these in the VVN Land Cover Insight or the VVN Land Cover Dashboard.

## 4. Video

Narrated, about 1 to 1.5 minutes, 1920x1080: cover, workflow overview, one slide per step with the code and figure, and a closing slide. The page plays `assets/videos/` with captions from `assets/captions/` (WebVTT, on by default).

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
- The "explore more" notes and the closing paragraph link to the Insight and the Dashboard.
