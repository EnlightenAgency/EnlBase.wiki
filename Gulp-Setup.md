##Setting up Gulp
0. Check to see if node is installed on your machine:
  * Mac:
    * Launch Terminal
    * Enter "node -v"
    * If a version number is returned (Example: "v0.12.6") node is installed. If the returned version number is 0.10.x or higher, move on to step 3, below.
    * If you get an error, or if the version is older than 0.10.x, install Node from http://nodejs.org
    * Installing Node will also install npm, the Node Package Manager that will be used to install all other build tool modules.
  * Windows
    * [TODO]
1. Install Node (if not already installed on your computer) from [http://nodejs.org](http://nodejs.org)
 * Make sure installed version is `0.10.x` or higher
 * Installing Node will also install `npm`, the Node Package Manager that will be used to install all other build tool modules
2. Install Gulp globally
 1. In a command prompt / terminal, type `npm install -g gulp`
   * If it fails, you may need to run the command as Administrator
 2. Ensure that you can type `gulp` and it is found in your path
   * If not, you may need to restart the command prompt or terminal window, or you may need to restart your computer
3. Navigate to the project folder root
4. Create a `package.json` file (see example in [package.json](https://github.com/EnlightenAgency/EnlBase/blob/master/package.json)) that includes the `devDependencies` required for the project. *Skip this step if `package.json` already exists.*
 * `package.json` is used by Node and NPM as a configuration file for the project
 * For build tool use, we should always add modules to the `devDependencies` object in `package.json` (`dependencies` object is for Node server dependencies that should exist in the production environment as well as development)
 * If setting up `package.json` from scratch, as modules are installed via `npm install`, add the `--save-dev` flag to add them to `devDependencies`
5. Run `npm install` from the project root to install all `devDependencies`
 * This will download all of hte modules listed in the `devDependencies` (and `dependencies`) objects and put them in a `/node_modules` folder
 * `/node_modules` should be excluded from source control
 * This step may take a few minutes as it downloads and installs all modules
 * If permission errors occur, the command may need to be run as a `sudo` user / administrator
6. Create a `Gulpfile.js` (start from [Gulpfile.js](https://github.com/EnlightenAgency/EnlBase/blob/master/Gulpfile.js))
 * Update paths and other configurations for project as necessary
 * See [Gulpfile-additional-options.js](https://github.com/EnlightenAgency/EnlBase/blob/master/Gulpfile-additional-options.js) for other tasks or setup options to include as-needed, as well as recommendations

### Running Gulp

Run Gulp in the command line from your project root (the folder that contains your `Gulpfile.js`)

* `gulp` - execute the default task
* `gulp TASKNAME` - execute a specific task

### Debugging Tip

If you find yourself unable to run gulp and encounter a "npm ERR! Error: Cannot find module 'readable-stream'" error, just delete the entire /node_modules folder and redo npm install.