# JavaScript

## File Structure
```
...
 |-- js
      |-- vendors
      |-- data
      |-- dist
      |-- [namespace]
...
```
* **vendors/** - for third-party JS files
* **data/** - for JSON files
* **dist/** - for output compiled files
* **[namespace]/** - e.g. `UM`, `UDR`, etc. for custom, project-based code
 * Don't just dump all hand-written coded files at the root
 * Categorize into sub-folders as needed
   * e.g. plugins/, controls/, pages/ etc.
   * Match code namespacing to folder structure

## Indentation
Use tabs (not spaces). Tabsize should be equivalent to `4` spaces.
* **Why?** For company-wide consistency, to reduce merge issues, and to improve readability and clear indentation

## Brackets and Formatting

* Starting backet always on the same line
 * **Why?** Avoids issues with automatic semicolon insertion
* Use semicolons: do not rely on automatic semicolon insertion
* Use line spaces and indentation to maintain code readability
* Quotes
 * Prefer single quotes rather than double quotes
 * Be consistent in the use of single or double quotes within the same file, e.g. when dealing with external scripts/plugin files

## Linting

"Linting" refers to using a tool to programmatically check JavaScript for errors and ensure that code is well-formed and follows best practices.

* [jsLint](http://jslint.com) - can be very "opinionated" about best practices
* [jsHint](http://jshint.com) - more options if the "rules" for jsLint are too restrictive

*See [Build Tools](https://github.com/EnlightenAgency/EnlBase/wiki/Build-Tools) for automated linting options.*

## Script Structure

### Revealing Module Pattern

```
projectName.pages.samplePage = (function() {
    var _pageVar;
  
    function init() {
        // do page specific stuff on module execution
    }

    function pageFunction() {
        return _pageVar;
    }

    // if this is a self-initializing module, call init() before return
    init();

    return {
        pageFunction: pageFunction
    }
})();

// Use (i.e. in a different module):
projectName.pages.samplePage.pageFunction();
// returns _pageVar value
```

### Initialization of modules

If all scripts have been concatenated (see [Build Tools](https://github.com/EnlightenAgency/EnlBase/wiki/Build-Tools)) initialize modules as needed by page or template with a `script` block before the closing `</body>` tag.

```
<script>
    projectName.pages.samplePage.init();
</script>
```

### Closures

*Related to the module pattern.* The functions created inside the scope of the module will be closures over the private elements in that module.

**Definition:** "A closure is created when a function is returned from another function, retaining its original scope."

* Functions that are returned from another function while referencing variable(s) defined in the first function's scope create a closure and retain the value of those variables, even if the returned function is called from a different scope.
* Variables referenced in the closure cannot be garbage collected when the first function is complete, and could create a memory leak

**Closure example:**
```
var foo = (function() {
    var bar = 'baz';
    return function() { return bar; }
})();

foo(); // returns the value of bar, which is 'baz'
bar; // undefined, out of scope
```

### Comments

Use `//` for comments.

* **Why?** If the characters `//` are consistently used for authoring comments, then the combination `/*...*/` can be used to comment out entire sections of code during development and debugging phases, because JavaScript does not allow comments to be nested using `/*...*/`.

*NOTE:* PhpStorm comments need to be formatted `/**`. Do we want to address this?

### Callback Functions

Prefer separate, named functions rather than nesting anonymous functions.

* **Avoid:** `$('selector').on('click', function(e) { functionName(e); });`
* **Use:** `$('selector').on('click', functionName);`

### Anonymous Functions

Use cases:
* Creation of new scope blocks
* To pass variables from an event handler to callback function, e.g.:
```
var anotherVar = 'A new var';
$('selector').on('click', function(e) { 
    functionName(e, anotherVar); 
});
```

### Eval

There are very few reasons to ever use `eval`. The preference should always be to use a library or built-in browser functions to deserialize JSON strings. 

* `$.parseJSON(jsonString);`
* `json.parse(jsonString);`

## jQuery

* If starting a brand new project, begin with the latest available final version of [jQuery](http://jquery.com)
 * Keep in mind `2.0`+ will not work with IE6, 7, or 8 (old IE)
 * `1.x` is feature compatible with `2.x` but retains support for old IE
 * In `3.0`, if you need to support IE8 and below, use `jQuery Compat 3.0`
* Chain functions when possible
 * **Why?** This eliminates the lookup
 * `$('selector').functionName().functionName();`
 * Start each chained function in a jQuery chain on a new line indented if longer than two functions
  ```
  $('selector')
      .functionName()
      .functionName()
      .functionName();
  ```
* Choose optimal selectors
 * jQuery Sizzle (selector engine) is extremely fast, so don't pre-optimize your selectors
 * Choose to use concise and readable selectors
    * **Avoid:** `.container .header ul li a`
    * **Use:** `.header a`
* Cache the lookup result in a variable if it will be reused
 * `var $element = $('selector');`
 * Prefix jQuery object variables with `$`
   * **Why?** Immediately obvious that the variable represents a jQuery object
* Prefer the use of a `for` loop rather than `.each()` when iterating over more than a few items
 * **Why?** Native `for` loops are faster than jQuery `.each`
* Use object notation for calls that can take multiple rules
 * **Avoid:** `$('selector').css('color', '#c00');`
 * **Use:** `$('selector').css({'color': '#c00'});`
    * **Why?** Allows additional properties to be added without modifying the structure

## JS Frameworks

### AngularJS

We have internal expertise and preferences for [AngularJS](http://www.angularjs.org), making it our recommended JavaScript framework when one is required.