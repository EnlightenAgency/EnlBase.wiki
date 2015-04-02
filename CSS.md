# CSS / Sass

## Indentation
Use tabs (not spaces). Tabsize should be equivalent to `4` spaces.
* **Why?** For company-wide consistency, to reduce merge issues, and to improve readability and clear indentation

## File Structure
```
...
 |-- css
      |-- fonts
      |-- sass
            |-- base
            |-- partials
            |-- pages
            |-- ui_components
            |-- vendors
...
```
* **fonts/** - any font files being served from the local server
* **sass/** - root level: would only include non-underscored Sass files that output compiled CSS files
 * **base/** - global, icons, reset/normalize, separate files for things like:
    * _buttons
    * _layout helpers
    * _vendor style overrides (if applicable)
    * _typography
 * **partials/** - specifically for any Sass files that don't output CSS:
    * _colors (color variable definitions)
    * _fonts (font variable definitions)
    * _mixins
    * _media query variables (if applicable)
    * _vendor variable overrides (if applicable)
 * **pages/** - style for individual templates
 * **ui_components/** - modular pieces of CSS, ie:
    * _header
    * _footer
    * _login panel
    * ...etc
 * **vendors/** - anything from an external plugin or framework
