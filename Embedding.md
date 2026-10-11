# Embedding

## Any web page

Copy `bench.css`, `js/bench-logic.js`, and `js/bench-app.js` from the repository, then add:

```html
<link rel="stylesheet" href="bench.css">
<div class="tmwb-bench" id="tmwb-bench" data-heading="h2"></div>
<script src="js/bench-logic.js"></script>
<script src="js/bench-app.js"></script>
```

`data-heading` sets the heading level of the tool's title (`h1` to `h6`, default `h1`). Everything is scoped under `.tmwb-bench` and sized in pixels. Only one copy can be on a page.

## Drupal

The repository includes `drupal/tmwb_bench_tools`, a Drupal 10/11 module.

1. Copy the folder to `web/modules/custom/`.
2. Enable **TMWB Bench Tools** (`drush en tmwb_bench_tools`).
3. Edit your text format (Configuration, Text formats and editors) and turn on **TMWB Bench Tools Embed**. The format must allow `div` elements with a `class` attribute.
4. In the body, switch to source mode and add:

```html
<div class="tmwb-bench-tools" data-heading="h2"></div>
```

The filter swaps the placeholder for the tool, loads its CSS and JavaScript, adds a server-rendered description for search engines, and optionally adds Schema.org `WebApplication` structured data.
