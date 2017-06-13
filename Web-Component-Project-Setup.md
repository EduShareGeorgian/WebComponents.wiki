### Create a new directory within the root of this repo

`mkdir myNewWidget`

### Initialize Project

This will create a package.json.

`npm init`
  
#### Example NPM init
```
C:\data\githubShared\WebComponents\myNewWidget>npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg> --save` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
name: (myNewWidget) my-new-widget
version: (1.0.0)
description: My new widget.
entry point: (index.js)
test command: jest
git repository: https://github.com/EduShareGeorgian/WebComponents
keywords: react,component
author: Todd Hiles
license: (ISC) MIT
About to write to C:\data\githubShared\WebComponents\myNewWidget\package.json:

{
  "name": "my-new-widget",
  "version": "1.0.0",
  "description": "My new widget.",
  "main": " ",
  "scripts": {
    "test": "jest"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/EduShareGeorgian/WebComponents.git"
  },
  "keywords": [
    "react",
    "component"
  ],
  "author": "Todd Hiles",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/EduShareGeorgian/WebComponents/issues"
  },
  "homepage": "https://github.com/EduShareGeorgian/WebComponents#readme"
}


Is this ok? (yes)

C:\data\githubShared\WebComponents\myNewWidget>
```

### Install React Component packages

`npm install --save react react-dom`

### Typescript setup 

#### Install the NPM packages
`npm install --save-dev typescript`

#### Configure Typescript

```json
{
  "compilerOptions": {
    /* Basic Options */                       
    "target": "es5",                          /* Specify ECMAScript target version: 'ES3' (default), 'ES5', 'ES2015', 'ES2016', 'ES2017', or 'ESNEXT'. */
    "module": "commonjs",                     /* Specify module code generation: 'commonjs', 'amd', 'system', 'umd' or 'es2015'. */
    // "lib": [],                             /* Specify library files to be included in the compilation:  */
    "allowJs": true,                       /* Allow javascript files to be compiled. */
    // "checkJs": true,                       /* Report errors in .js files. */
    "jsx": "react",                     /* Specify JSX code generation: 'preserve', 'react-native', or 'react'. */
    // "declaration": true,                   /* Generates corresponding '.d.ts' file. */
    "sourceMap": true,                     /* Generates corresponding '.map' file. */
    // "outFile": "./",                       /* Concatenate and emit output to single file. */
    "outDir": "./dist/",                        /* Redirect output structure to the directory. */
    // "rootDir": "./",                       /* Specify the root directory of input files. Use to control the output directory structure with --outDir. */
    // "removeComments": true,                /* Do not emit comments to output. */
    // "noEmit": true,                        /* Do not emit outputs. */
    // "importHelpers": true,                 /* Import emit helpers from 'tslib'. */
    // "downlevelIteration": true,            /* Provide full support for iterables in 'for-of', spread, and destructuring when targeting 'ES5' or 'ES3'. */
    // "isolatedModules": true,               /* Transpile each file as a separate module (similar to 'ts.transpileModule'). */
    "listEmittedFiles": true,
                                              
    /* Strict Type-Checking Options */        
    "strict": false,                           /* Enable all strict type-checking options. */
    "noImplicitAny": true,                 /* Raise error on expressions and declarations with an implied 'any' type. */
    // "strictNullChecks": true,              /* Enable strict null checks. */
    // "noImplicitThis": true,                /* Raise error on 'this' expressions with an implied 'any' type. */
    // "alwaysStrict": true,                  /* Parse in strict mode and emit "use strict" for each source file. */
                                              
    /* Additional Checks */                   
    // "noUnusedLocals": true,                /* Report errors on unused locals. */
    // "noUnusedParameters": true,            /* Report errors on unused parameters. */
    // "noImplicitReturns": true,             /* Report error when not all code paths in function return a value. */
    // "noFallthroughCasesInSwitch": true,    /* Report errors for fallthrough cases in switch statement. */
                                              
    /* Module Resolution Options */           
    // "moduleResolution": "node",            /* Specify module resolution strategy: 'node' (Node.js) or 'classic' (TypeScript pre-1.6). */
    // "baseUrl": "./",                       /* Base directory to resolve non-absolute module names. */
    // "paths": {},                           /* A series of entries which re-map imports to lookup locations relative to the 'baseUrl'. */
    // "rootDirs": [],                        /* List of root folders whose combined content represents the structure of the project at runtime. */
    // "typeRoots": [],                       /* List of folders to include type definitions from. */
    // "types": [],                           /* Type declaration files to be included in compilation. */
    "allowSyntheticDefaultImports": true     /* Allow default imports from modules with no default export. This does not affect code emit, just typechecking. */
                                              
    /* Source Map Options */                  
    // "sourceRoot": "./",                    /* Specify the location where debugger should locate TypeScript files instead of source locations. */
    // "mapRoot": "./",                       /* Specify the location where debugger should locate map files instead of generated locations. */
    // "inlineSourceMap": true,               /* Emit a single file with source maps instead of having a separate file. */
    // "inlineSources": true,                 /* Emit the source alongside the sourcemaps within a single file; requires '--inlineSourceMap' or '--sourceMap' to be set. */
                                              
    /* Experimental Options */                
    // "experimentalDecorators": true,        /* Enables experimental support for ES7 decorators. */
    // "emitDecoratorMetadata": true,         /* Enables experimental support for emitting type metadata for decorators. */
  },
  "include" : [
    "./components/**/*"
  ],
  "exclude": [
    // "node_modules"
  ]
}
```

### Install Bundler and Loaders (Webpack)

`npm install -g webpack`
  
The bundler loads all resources associated with a specified main entry point and creates an optimized output file containing only what is required.  The Webpack bundler is configured with an ordered set of `rules`, previously called `loaders`, each responsible for transforming input to output. 

`npm install --save-dev awesome-typescript-loader babel-loader source-map-loader`

* [awesome-typescript-loader](https://github.com/s-panferov/awesome-typescript-loader) uses the local `tsconfig.json` and is the first loader to process the input.
* [babel-loader](https://github.com/babel/babel-loader) uses the local babel configuration within the `babel` configuration section of the `package.json` or otherwise the `.babelrc`
* [source-map-loader](https://github.com/webpack-contrib/source-map-loader) re-processes any source-maps to ensure useful browser behaviour.  


### Configure Webpack

`webpack.config.js`

```javascript
var path = require('path');
var webpack = require('webpack');

module.exports = {
    entry: './index.js',
    output: {
        path: __dirname + "/dist",
        filename: 'PlaceOfInterest.js',
        publicPath: '/components/'
    },
    // Enable sourcemaps for debugging webpack's output.
    devtool: "source-map",
    resolve: {
        // Add '.ts' and '.tsx' as resolvable extensions.
        extensions: [".ts", ".tsx", ".js", ".jsx", ".json"]
    },

    module: {
        // Important: The Loader Pipeline processing order is reverse of this list.  The first loader to process an input file is the last loader in this list.
        loaders: [
            // All output '.js' files will have any sourcemaps re-processed by 'source-map-loader'.
            {
                enforce: "pre",
                test: /\.js$/,
                loader: "source-map-loader"
            },
            {
                test: /.[tj]sx?$/,
                loader: 'babel-loader',
                include: path.join(__dirname, 'components'),
                exclude: /node_modules/,
                query: {
                    presets: ['es2015', 'react']
                }
            },
            // All files with a '.ts' or '.tsx' extension will be handled by 'awesome-typescript-loader'.
            {
                test: /\.tsx?$/,
                loader: "awesome-typescript-loader"
            },
        ]
    },
    // When importing a module whose path matches one of the following, just
    // assume a corresponding global variable exists and use that instead.
    // This is important because it allows us to avoid bundling all of our
    // dependencies, which allows browsers to cache those libraries between builds.
    externals: {
        "react": "React",
        "react-dom": "ReactDOM",
        "office-ui-fabric-react": "OfficeUiFabricReact"
    }
};
```

_TODO: Ensure a minified verison of office-ui-fabric-react is assigned to the OfficeUiFabricReact global variable _