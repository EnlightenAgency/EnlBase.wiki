# CSS

We have selected [Sass](http://sass-lang.com/) as our preprocessor of choice, specifically the "Sassy CSS" `SCSS` syntax, which utilizes curly braces and is whitespace-insensitive.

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

## Indentation
Use tabs (not spaces). Tabsize should be equivalent to `4` spaces.
* **Why?** For company-wide consistency, to reduce merge issues, and to improve readability and clear indentation

## Brackets and Formatting

* Selector and opening bracket should be on the same line separated by one space, e.g. `.selectorName {`
* One selector per line: for two or more different selectors, keep each on its own line
* One style per line
* Closing bracket on its own line
* End all styles with a semicolon (don't skip the last line)
* Use camel case for module name, e.g. `.userLogin { }`
* Use dashes when referencing a class that has a generic instance and you are creating a more specific version, e.g. `.panel { }  .panel-userLogin { }`

```
.selector,
.anotherSelector,
.thirdSelector {
    color: $color-text;
    display: inline-block;
}
.selector-someWidget {
    padding: 2%;
}
```

## Browser prefixes

We would prefer to use an autoprefixer - see [Build Tools](https://github.com/EnlightenAgency/EnlBase/wiki/Build-Tools) and example [Gulpfile.js](https://github.com/EnlightenAgency/EnlBase/blob/master/Gulpfile.js) for more information. If not using an autoprefixer:

* Unprefixed style should always be last in the ruleset
 * **Why?** As browsers start to support unprefixed styles, last styles defined will override previous styles. If supported, the browser will use the standard, unprefixed version.
* Check for browser support and current recommendations using the following sites:
 * [caniuse](http://caniuse.com)
 * [HTML5 Please](http://html5please.com)
* Recommended prefixes
 * `-webkit-` Chrome, Safari, Mobile Safari, Android Browser, other webkit variants
 * `-moz-` Firefox, Mobile Firefox
 * `-ms-` Internet Explorer, Mobile IE
 * Check browser matrix per project and only use prefixes for browsers that may not support the desired styles without them

## Media Queries

If IE8 support is needed, use [respond.js](https://github.com/scottjehl/Respond) for min and max-width.

## Combo of Reset and Normalize

See [ENLBase](https://github.com/EnlightenAgency/EnlBase)

## General Style Guidelines

### Avoid browser specific styles

* Consider how your styles will be interpreted by the browser with the lowest CSS support, and code with that in mind. Try not to create "magic numbers" for 6 different browsers
 * **Avoid:** `.btn {width: 362px;} .ie8 .btn {width: 360px;}`
* If absolutely necessary, use `html` classes from conditional comments for old IE versions
* Only use hacks when all else has failed!

### Only use classes to define styles

Do not use IDs in stylesheets.

### Don't overspecify styles

* **Avoid:** `.container .header ul li a`
* **Use:** `.header a`

*See [Sass: Nesting](https://github.com/EnlightenAgency/EnlBase/wiki/CSS#nesting) for additional information.*

Avoid specifying tag names with classes (wherever possible).

* **Avoid:** `ul.nav`
* **Use:** `.nav`

### Avoid child and sibling selectors (`+`, `~`, `>`)

Use class names instead (wherever possible). 

**Possible Exceptions:** You may need child or sibling selectors for nested navigation or HTML that comes from pre-generated sources.

### Modularize repeated styles

* Only use module-specific names if the style will not be reused elsewhere
* Use specificity to override specific styles rather than creating a new class when elements already exist in the base/global styles
 * Don't create new style definitions (`.containerBtn`) that duplicate pre-existing styles (`.btn`)
 * **Avoid:** `.moduleName-header { }`
 * **Use:** `.moduleName .header { }`
* Try to keep specificity to two levels. If there is a need to target deeper/nested elements, use the module name and a class for that element, skipping any elements in between to keep specificity to a minimum, e.g. 
`.moduleName .headerIcon` for:
```
<div class="moduleName">
    <header class="header">
        <i class="headerIcon">
```
* Use small, generic classes
 * `.btn` might contain `display`, `gradient`, `border`, `border-radius`, `font-size`, `font-style`, `color`
    * Leave out layout properties from the generic definition such as `width`, `height`, `float`
    * Add layout properties in a more specific area
 * If you often have to override the "generic" styles in a sub-container, they are not generic enough
 * e.g. `.btn-warning` might have a different background color than the "standard" button and its specific layout styles

## Sass Guidelines

### Variables
All variable references should be defined at the top of the file.

##### Color

* Only define global color variables in `_colors.scss` for colors that will be frequently reused, not one-off usages
* When defining color variables, define by purpose
 * `$body-copy-light`, `$body-copy-dark`, `$background-dark`, `$background-primary`, etc.
* If using branded colors, define as `$brand-colorName`
 * `$brand-maize` for U of M
    * Since the color name may not actually be referenced, be sure to use editor plugins so that hex values can be visually identified. See recommendations in [Plugins](https://github.com/EnlightenAgency/EnlBase/wiki/Plugins)
* For modules that have repeatedly used colors, define color variables at the top of that module's `SCSS` file. If reusing colors from other modules, move the global color variable definition (`_colors.scss`).

##### Font Families

Do not name variables the name of the font family itself (as that might change). Instead, reference the type of font:

* `$body-text-font-stack: Arial, sans-serif;`
* `$sans-serif-light-font-stack: HelveticaNeueW01-Thin, Arial, sans-serif;`
* `$serif-font-stack: Georgia, 'Times New Roman', serif;`

##### Media Query Breakpoints

These come included in most (or all) CSS frameworks, so definitions are only needed if not using a framework. Examples:

* `$small` (<= 767)
* `$medium` (768 - 979)
* `$large` (>= 980)

##### Numbers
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

### Mixins
**Don't Abuse!** If you find yourself including the same mixin a lot (not passing values), you may want to use a class instead.

**Good Use Case:** Passing a value into a mixin (like functions)
