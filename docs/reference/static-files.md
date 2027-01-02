# Static files

The package ships its files under `page_tours/` in Django's static files. Nothing is loaded from another site.

| File | What it is | Needed for |
|---|---|---|
| `page_tours/page-tours.css` | The package's stylesheet. It imports Driver.js's styles into a cascade layer named `page-tours`, the lowest on the page, so any style of yours wins. Link it in `<head>`. | Every page with a tour, hints or a checklist. |
| `page_tours/page-tours.js` | Finds the declaration a page outputs and plays it. Load it after Driver.js. | Every page with one. |
| `page_tours/vendor/driver.js-1.11.0/driver.js.iife.js` | Driver.js 1.11.0. | Tours. |
| `page_tours/vendor/driver.js-1.11.0/hints.iife.js` | The hints build of Driver.js, loaded after the main script. | [Hints](../developer/hints.md). |
| `page_tours/vendor/driver.js-1.11.0/checklist.iife.js` | The checklist build of Driver.js, loaded after the hints one. | [Checklists](../developer/checklists.md). |
| `page_tours/vendor/driver.js-1.11.0/driver.css`, `hints.css`, `checklist.css` | Driver.js's own styles, imported by `page-tours.css`. Do not link them yourself. | Loaded for you. |

[Installation](../developer/installation.md) gives the tags to write. The page's own declaration is output with `{{ tour }}`, as `<script id="page-tours-<kind>" type="application/json">`.

## Attributes the script looks for

| Attribute | On | What it does |
|---|---|---|
| `data-page-tour-replay` | A control you place | Plays the page's tour again. See [Replaying a tour](../developer/replaying-a-tour.md). |
| `data-page-hints-restore` | A control you place | Shows the page's hints again. See [Hints](../developer/hints.md). |
| `data-page-checklist-toggle` | A control you place | Opens and closes the page's checklist. See [Checklists](../developer/checklists.md). |
