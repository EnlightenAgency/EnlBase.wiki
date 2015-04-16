# Build Tools

We have a preference for [Gulp](http://gulpjs.com/), though there are some legacy projects utilizing [Grunt](http://gruntjs.com/). We recommend using Gulp when setting up a new project.

## Gulp
* See [Gulp Setup Documentation](https://github.com/EnlightenAgency/EnlBase/wiki/Gulp-Setup) for detailed instructions on getting Gulp setup and running locally.

The Gulp file should be structured as follows (see [EnlBase Gulpfile](https://github.com/EnlightenAgency/EnlBase/blob/master/Gulpfile.js) for example)
* `Require` statements including any modules or external files needed
* Project specific variables setting up file paths or other custom functionality
* Task functions
* Task definitions
 * Task definitions should just reference the functions for that task, should not use anonymous functions
    * **Avoid**: `gulp.task('scripts', function() { /*...*/ });`
    * **Use**: `gulp.task('scripts', scripts);` (where `scripts` is a function declared elsewhere)
