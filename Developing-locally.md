Sometimes the best, or only, place to develop and debug a package is as it is being within another application.

The _"make change, publish to npm, pull to project"_ process is too slow, and risks having a broken or debug version of the package being deployed by other users of the package.

A better solution is to clone the project directly into the node_modules directory of your project and make changes there.

#### Step 1 - Install your project

    cd <projectDir>/node_modules  
    rm -r vue-xxxx
    git clone https://github.com/xxxx/vue-xxxx.git
    cd vue-xxxx
    npm install
    npm run build-bundle

#### Step 2 - Option A
After each code change, rebuild the bundle.

    npm run build-bundle

#### Step 2 - Option B
For many projects, this option will allow live reload of the application each time you change the code, however it will not republish the artifacts in the `dist` directory.

    rm -r node_modules

Modify package.json, and change the `main` entry point from:

    "main": "./dist/vue-xxxx.common.js",

to...
 
    "main": "./src/components/index.js",

This option however will NOT update the CSS file `vue-xxxx/dist/vue-xxxx.css`. To rebuild this file you will need to run `npm install` and `npm run build-bundle` again.

## Beware
1. If you run `npm-install` in your project directory, it will overwrite any changes you've made to your package.

2. Do not check in `package.json` if you've made the changes mentioned in Option 2B.

3. If you are using option 2B and see the error `Module build failed: TypeError: this.setDynamic is not a function` then remove the node_modules directory _in your vue-xxx package_ directory (not the main project) and restart your server.

