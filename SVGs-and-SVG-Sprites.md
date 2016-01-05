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

## SVG Spriting

SVG sprites combine a collection of SVGs into a single file, similar to other image spriting techniques. A Gulp task can be used to take a collection of paths containing SVGs and pass them to `gulp-svg-sprite`. That will output a single SVG sprite consisting of all of the SVGs in the paths passed in. 

_Optional_: Use `imagemin-svgo` to minify SVGs prior to combining them, removing unnecessary information and reducing the overall size of the SVG sprite.

## Setting up a project

1. Create a folder for SVG source files
  * i.e. `images/svg`
2. Add the required `npm` module to the project:
  * `npm install gulp-svg-sprite`
  * _Optional_: `npm install imagemin-svgo`
3. Setup the Gulpfile tasks

        // SVGs
        var svgo = require('imagemin-svgo');
        var svgSprite = require('gulp-svg-sprite');
        // ...
        
        // Image Minification and compression
        function compressImages() {
            var svgoOpts = [
                {removeViewBox: false}
            ];
            return gulp.src(svgPath)
                .pipe(imagemin({
                    progressive: true,
                    svgoPlugins: svgoOpts,
                    use: [
                        svgo()
                    ]
                })).on('error', errorHandler)
                .pipe(gulp.dest(destPath));
        }
        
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
        
        gulp.task('compressImages', compressImages);
        gulp.task('spriteSVGs', spriteSVGs);

4. Add [`svg4everybody.js`](https://github.com/EnlightenAgency/EnlBase/blob/master/src/js/vendors/svg4everybody.js) for sprite support in Internet Explorer (even IE11, unfortunately).
