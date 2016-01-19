The purpose of this guide is to describe how to download the latest version of Foundation and integrate it with the ENLBase project. Adjust pathing as necessary for other projects.

## Installing Foundation

Use `npm` to get a copy of the latest version of Foundation locally. Must have Node + npm installed, and be in your project directory which has a `package.json` file created. 

1. Execute `npm install foundation-sites` to download all of the Foundation Sites files. `npm` will create a `foundation-sites` folder in the `node_modules` folder in the root of your project.

### Include the SCSS
1. Create a `foundation` folder in the `css/scss/vendors` folder
2. Copy the SCSS folder from `node_modules/foundation-sites` to the `css/scss/vendors/foundation` folder
3. Copy the either `foundation.scss` or foundation-flex.scss` from `node_modules/foundation-sites/assets` to the `css/scss/vendors/foundation` folder, depending on which version of the grid is desired, and rename to `_foundation-base.scss`
4. Edit `_foundation-base.scss` to include the settings file before Foundation is included - `@import './scss/settings/settings';`
5. Create (if it doesn't exist) or edit a `_vendors.scss` file in the `css/scss/vendors` folder, and add a reference to `foundation-base`

        // Foundation
        @import './foundation/foundation-base';
        @include foundation-everything($flex: true);

### Include the JS *(optional)*
1. Create a `foundation` folder in the `js/vendors` folder
2. Copy all of the individual foundation JavaScript files from `node_modules/foundation-sites/js` to `js/vendors/foundation`
3. If using Gulp to build, update the 'vendor' path array in the Gulpfile to include the specific Foundation JavaScript files required. Example:

        var siteScripts = {
            'vendor': [
                paths.scripts.src + 'vendors/jquery-2.1.
                paths.scripts.src + 'vendors/foundation/foundation.js',
                paths.scripts.src + 'vendors/foundation/foundation.accordion.js',
                paths.scripts.src + 'vendors/foundation/foundation.dropdown.js',
                paths.scripts.src + 'vendors/foundation/foundation.interchange.js',
                paths.scripts.src + 'vendors/foundation/foundation.tab.js',
                paths.scripts.src + 'vendors/foundation/foundation.slider.js',
                paths.scripts.src + 'vendors/foundation/foundation.tooltip.js'
            ]
        }
