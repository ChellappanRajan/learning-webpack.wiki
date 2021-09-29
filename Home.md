Problem
     There are two ways we can load scripts in html page. One is creating new js file adding using script src attribute.
     Another way is to add inline scripts.
      
   But these two approach are not scalable.
   It will create lot of issue like data scope leak.
   Avoid this we can use IIFE. 
   
Node Js
   Node js is repl or program for runnuing js code. In node js there is no DOM. How we will inculde script?
     For this nodejs come with some module It's called commonJS.
 
CommonJS module has no browser support, Common JS Resolution algorithm are veryslow since it's synchronus. Circular reference Isuue.
Npm is package registry to share common js module codes.

To publish webmodule on npm we need
Linkers/Bundlers

ESM completely different from ES2015 Module

ESM for browser is very slow.

Webpack is module bundler for all module system.

Webpack config

webpack.config.js
**Core Concept**

It will start with single entry file
index-->some module-->other module
entry
Tell webpack where to start

output
Tell webpack where to put the compiled code

Loaders
 Basically module it will take source file and modified the source.

Plugins
   Add additional functionalities in webpack. More access to compiler API.

