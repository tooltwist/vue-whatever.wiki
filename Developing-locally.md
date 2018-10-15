Sometimes the best, or only, place to develop and debug a package is as it is being within another application.

The _"make change, publish to npm, pull to project"_ process is too slow, and risks having a broken or debug version of the package being deployed by other users of the package.

A better solution is to clone the project directly into the node_modules directory of your project and make changes there.

#### Step 1 - Install your project

    cd <projectDir>/node_modules  
    rm -r vue-xxxx
    git clone https://github.com/xxxx/vue-xxxx.git

#### Step 2 - Change the entry point

    cd vue-xxxx
    npm install
    npm run build-bundle

#### Step 3 - Work on your package  
You can now modify the source code of the package, and your changes should be reflected in your project.

  "main": "./dist/vue-docservice.common.js",
  "main": "./src/components/index.js",

    
Nuxt:



If you are using Nuxt, change the 

#### Beware
If you run `npm-install` in your project directory, it will overwrite any changes you've made to your package.
    