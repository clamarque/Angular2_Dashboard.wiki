Welcome to the Angular2_Dashboard wiki!

##Install NodeJS & NPM

> Then, you'll create a new directory, and use `npm init` for create our package.json in this new empty directory.

##Install TypeScript

`npm install -g typescript` (--save-dev is optional)

> Then, initialize the file 'tsconfig.json' that stores compiler options 'typescript' and to guide the TypeScript compiler.

`tsc --init --target es5 --sourceMap --experimentalDecorators --emitDecoratorMetadata`

The sourceMap option allows generating source maps, i.e. files that contain a mapping between the generated ES5 code and the
original TypeScript code. Those source maps are used by the browser to let you debug the ES5 code it executes by stepping through the original TypeScript code that you have written.

We must tell the compiler to ignore one or the other. We removed the main set from consideration in the exclude section of our tsconfig.json file:
`{
  "exclude": [
    "node_modules",
    "typings/main",
    "typings/main.d.ts"
  ]
}`
> if you want use a folder 'dev' and that 'tsc' redirect to another folder, add in CompilerOptions -> "outDir": "./app"

### Install Typings 

Then, install Typings (Typings is the simple way to manage and install TypeScript definitions  https://github.com/typings/typings)

 `npm install --save-dev typings -g`
 
 after, create a file manually named 'typings.json'. Now we use TypeScript type definition files — d.ts files — to tell the compiler about the libraries we load. Sadly, many libraries — jQuery, Jasmine, and Lodash among them — do not include d.ts files in their npm packages.The typings tool can find and fetch these files for us.We installed the typings tool with npm (it's listed among the devDependencies in the package.json) and added an npm script to run that tool automatically after npm installation completes:
 
 `{"scripts":{"postinstall":"typings install"}}`
 
 This typings tool command installs the d.ts files that we identify in a typings.json.
 
 We can also run the typings tool ourselves with (need create a file typings.json for that)
 
 `typings list`
 
 `typings install`
 
 > if you don't find the dependencies, you can search the dependance with typings search jasmine


 `typings install jasmine --ambient --save`
 
 `typings install es6-shim --ambient --save`



###Install Angular 2

 `npm install --save angular2`
 
 Angular 2 will be install with this dependencies:
 
 `reflect-metadata` - for using decorators.
 
 `es6-shim` and `es6-promise` - To be sure that our browser will have everything needed.
 
 `rxjs` - for reactive programming.
 
 `zone.js` - doing the heavy lifting of running our code in isolated zones for
detecting the changes

> If you are using npm3, then you have to install all of those separately


### Run the App
 
We must included a number of npm scripts in our suggested package.json to handle common development tasks:

 `npm install concurrently --save-dev`
 
 `npm install lite-server --save-dev`
 
  `npm install systemjs --save-dev`

 and add this in our package.json:
 
  `{"scripts": {  "start": "concurrently \"npm run tsc:w\" \"npm run lite\" ",
    "tsc": "tsc",
    "tsc:w": "tsc -w",
    "lite": "lite-server",
    "typings": "typings",
    "postinstall": "typings install"
  }
  }
 `
 
 We execute most npm scripts in the following way: npm run + script-name. Some commands (such as start don't require the run keyword).

 Here's what these scripts do:

  `npm start` - runs the compiler and a server at the same time, both in "watch mode"

  `npm run tsc` - runs the TypeScript compiler once

  `npm run tsc:w` - runs the TypeScript compiler in watch mode; the process keeps running, awaiting changes to TypeScript files and  re-compiling when it sees them

  `npm run lite` - runs the lite-server, a light-weight, static file server with excellent support for Angular apps that use routing

  `npm run typings` - runs the typings tool

  `npm run postinstall` - called by npm automatically after it successfully completes package installation. This script installs the TypeScript definition files defined in typings.json
  
  
  > or we can install a http server for run our app with  `npm install -g http-server` and run the app with 'http-server' , then open on [http://localhost:8080/](http://localhost:8080/)