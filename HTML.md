# HTML
## DocType
Use html5 doctype for everything: `<!DOCTYPE html>`

## Indentation
Use tabs (not spaces). Tabsize should be equivalent to `4` spaces.
* **Why?** For company-wide consistency, to reduce merge issues, and to improve readability and clear indentation

## Where to load files

### JavaScript
* Place `<script>` calls at the bottom of the `html` file, just before closing body tag: `</body>`
 * **Why?** This way script files do not prevent or slow page load
* All JS files should be locally referenced if available (API files, such as Google Maps, Facebook, etc. will most likely need to be referenced externally)
 * **Why?** There is not a significant load speed / caching benefit to using a CDN and local files can be bundled with other vendor files if necessary
* *Special Cases:* ie., Shims, Modernizr: these often require loading in the `<head>`
 * **Why?** Some files need to be executed as soon as possible

### CSS
* Place `<link rel="stylesheet">` calls in the `<head>`

## HTML5
If support for IE8 is required, then include a JS shim, such as:
* [http://code.google.com/p/html5shim](http://code.google.com/p/html5shim)
* [http://modernizr.com](http://modernizr.com)

### List of recommended `HTML5` elements
Use when semantically logical.
* `<article>`
 * Self-contained content with the ability to be independently distributable
 * Functionally "standalone"
 * **Yes**: `<article class="blogPost">`
 * **No**: `<div class="blogPost">`
* `<section>`
 * For building-block sections of the site
 * Generic, thematic grouping
 * **Yes**: `<section class="products">`
 * **No**: `<div class="products">`
