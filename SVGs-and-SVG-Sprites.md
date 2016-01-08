## SVGs

It is our recommendation to use SVGs for vector-based images and icons. 

Advantages include:

* Resolution Independence
* Uses an XML-compatible format to define its rendering shapes
* Reduce Unnecessary HTTP Requests (via SVG Spriting)

## Design Considerations

It is important that SVGs from Design follow some basic best practices to avoid bloat and display issues:

* Do not set a color to paths unless creating an SVG element with specific colors
  * That allows the developer to assign any color (or black by default) required by the design
* Remove paths that go behind other paths to reduce complexity (and therefore size)
* Reduce use of stroke where possible, and prefer paths; If a stroke is used, like paths it should not have an explicit color set unless that is the only color it will be
  * That allows the developer to assign any color (or black by default) required by the design
* To output SVGs from Illustrator, select "Save As" and use the profile SVG 1.1 in the SVG Options dialog

## SVG Automated Exporting

Here is a nice write up on using an automated Illustrator script to export Layers as SVG. This can save a ton of time. [How to Export Multiple Layers to SVG](http://blog.iconfinder.com/how-to-export-multiple-layers-to-svg-files-in-adobe-illustrator/)

Essentially here are the steps

1. Make sure all your icons are are in separate layers, and place them in root in the layers panel (see screenshot). An icon can have multiple sublayers, that won’t affect the export.
2. Download the newest version of the script from Github. [Download Script Here](https://gist.github.com/TomByrne/7816376/download)
3. Now place the script in your Illustrator Scripts folder:
4. To export your icons, go to the menu: File > Scripts > MultiExporter
5. A modal will open and present you with a lot of options for stuff like prefixing and format. Remember to select SVG as your format. _Also remember that the default filenames will be the name of your layer. So name your layers before exporting._
6. Sit back and drink your coffee

## SVG Spriting

SVG sprites combine a collection of SVGs into a single file, similar to other image spriting techniques. A Gulp task can be used to take a collection of paths containing SVGs and pass them to `gulp-svg-sprite`. That will output a single SVG sprite consisting of all of the SVGs in the paths passed in. 

## Setting up a project

1. Create a folder for SVG source files
  * i.e. `images/svg`
2. Add the required `npm` module to the project:
  * `npm install gulp-svg-sprite`
3. Setup the Gulpfile tasks *(TODO: update paths for source and destination)*

        // SVGs
        var svgSprite = require('gulp-svg-sprite');
        // ...
        
        // Turn SVG files into SVG Sprite
        function spriteSVGs() {
            var svgSpriteConfig = {
                    mode: {
                        css: false,
                        symbol: {
                            dest: imageDestPath
                        }
                    },
                    shape: {
                        dimension: {
                            precision: -1,
                        },
                        transform: [
                            {
                                svgo: {removeViewBox: false}
                            }
                        ]
                    }
                };

            return gulp.src(svgPath)
                .pipe(svgSprite(svgSpriteConfig)).on('error', errorHandler)
                .pipe(gulp.dest('.'));
        }
        // ...
        
        gulp.task('spriteSVGs', spriteSVGs);

4. Add [`svg4everybody.js`](https://github.com/jonathantneal/svg4everybody/blob/master/dist/svg4everybody.js) for sprite support in Internet Explorer (even IE11, unfortunately).