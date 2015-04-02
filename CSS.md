# CSS

We have selected [Sass](http://sass-lang.com/) as our preprocessor of choice, specifically the "Sassy CSS" `SCSS` syntax, which utilizes curly braces and is whitespace-insensitive.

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

## Sass Guidelines

### Variables
All variable references should be defined at the top of the file.

#### Color

* Only define global color variables in `_colors.scss` for colors that will be frequently reused, not one-off usages
* When defining color variables, define by purpose
 * `$body-copy-light`, `$body-copy-dark`, `$background-dark`, `$background-primary`, etc.
* If using branded colors, define as `$brand-colorName`
 * `$brand-maize` for U of M
    * Since the color name may not actually be referenced, be sure to use editor plugins so that hex values can be visually identified. See recommendations in [Plugins](https://github.com/EnlightenAgency/EnlBase/wiki/Plugins)
* For modules that have repeatedly used colors, define color variables at the top of that module's `SCSS` file. If reusing colors from other modules, move the global color variable definition (`_colors.scss`).

#### Font Families

Do not name variables the name of the font family itself (as that might change). Instead, reference the type of font:

* `$body-text-font-stack: Arial, sans-serif;`
* `$sans-serif-light-font-stack: HelveticaNeueW01-Thin, Arial, sans-serif;`
* `$serif-font-stack: Georgia, 'Times New Roman', serif;`

#### Media Query Breakpoints

These come included in most (or all) CSS frameworks, so definitions are only needed if not using a framework. Examples:

* `$small (< 768)`
* `$medium (768 - 979)`
* `$large (> 979)`

#### Numbers
Use for repeated values. Example:
* `$login-panel-width: 300px;`

### Nesting

Nest sparingly; keep things as flat as possible. Don't nest for the sake of visual ease.

**Exceptions:**

* Ampersand `&`
 * Pseudo selectors: `&:hover`, `&:before`
 * Concatenation: 
 ```
 .btn {
     &-error { }
     &-pdf { }
 }
 ```
* For mandatory additional specificity:
```
.login-panel {
    .btn { }
}
```

### Using `@extend`

Avoid `@extend`! If you have control over the markup, use classes directly in the markup (`<a href="" class="btn"></a>`) instead of using `@extend`

**Potential Exception:** If you do not have control over the markup (such as CMS generated content, etc.) then extending your already defined generic classes could be useful (`.login-panel a { @extend .btn; }`)