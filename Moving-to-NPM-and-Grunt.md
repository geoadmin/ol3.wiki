This is a collection of information about, and hopefully decisions for, a move away from pake/build.py to nodejs for the cli development tool chain.

## Approach

The following is based on the assumption that there is general agreement to move the cli development tools to NodeJS, at least where possible.  

The primary tool for managing dependencies and invoking various development tasks will be `npm`, which is included with all recent NodeJS versions.  

The actual development tasks will be run via [Grunt](gruntjs.com).  Grunt requires a grunt-cli module to be installed.  To avoid another dependency the user has to install, it can be installed as a direct dependency via npm and various grunt tasks can be invoked by npm via scripts.  This will keep some consistency in the command line descriptions (npm install, npm test, npm build etc) and keep the prerequisites to a minimum.

## Installation

### From Source
`git clone https://github.com/openlayers/ol3.git`

`cd ol3`

`npm install`

### From NPM

_assuming we publish an ol3 package with npm_

`npm install ol3`

### Steps

Both `npm install` and `npm install ol3` will process the `package.json` dependencies (and devDependencies if the environment variable `NODE_ENV` is **not** set to `production`).  The `postinstall` script can be used to run an initial build if desired, this is what Tim has currently set up in his [use-node PR](https://github.com/openlayers/ol3/pull/804).

## Build Targets

### Current Situation

**WIP** - this is an attempt to map what build.py currently does for various targets

* build - build `ol.css`, `ol.js`, `ol-simple.js` and `ol-whitespace.js`

* check - runs `lint`, builds `ol.css`, `ol-all.js`, runs `test` 

* todo/fixme - greps code for TODO and FIXME comments

* integration-test - runs `lint`, `build`, `build-all`, `test`, `build-examples`, `check-examples`, `doc`

* build-all - builds `ol-all.js`

* build-examples -  runs `examples`, `EXAMPLES_COMBINED`

* examples - ultimately runs bin/exampleparser.py

* lint - runs gjslint on recently modified src, generated and requires files and a whitespace check

* plovr - installs plovr

* doc - builds documentation 

* test-deps

* test

* checkdeps - checks for the existence of executables that cannot be managed by ol3, i.e. java, python, git, gjslint, jsdoc, phantomjs (NOTE we can pare this down with npm)

* reallyclean

* serve - runs `plover`, `test-deps` and `examples`

* serve-integration-test - runs `plovr`, `test-deps`, `INTERNAL_SRC` and runs plovr on ol-all.json and test.json.

* host-resources - cleans build/hosts/<branch>/resources and deploys new resources there

* host-examples - runs `build`, `host-resources`, `examples`

## NPM scripts

* postinstall - grunt install

* test - what Tim did!

* integration-test - does this make sense if the examples are no longer _built_?

* build - grunt build

* doc - grunt doc

* lint - grunt lint 

* clean - grunt clean

* reallyclean

* todo/fixme - grunt todo

### Grunt Tasks

what grunt tasks are required (based on npm script targets) and how we can potentially satisfy them

* install - (custom code here) install / update dependencies

  * [http://dl.google.com/closure-compiler/compiler-latest.zip](http://dl.google.com/closure-compiler/compiler-latest.zip)
  
  * [http://closure-library.googlecode.com/files/closure-library-20130212-95c19e7f0f5f.zip](http://closure-library.googlecode.com/files/closure-library-20130212-95c19e7f0f5f.zip) - **or** `git clone https://code.google.com/p/closure-library/ build/closure-library`

  * it would be nice to pick up environment variables that would use existing versions that a developer might install elsewhere and avoid downloading/installing dependencies
  * how do we make sure the dependencies are updated?  Is there an automatic way to do this or is it the responsibility of the developer to periodically do something (clean perhaps?) to trigger an update

* check
  * check dependencies, not sure if this needs to be a task or not … 

* todo - [https://npmjs.org/package/grunt-todos](https://npmjs.org/package/grunt-todos)

* lint - [https://npmjs.org/package/grunt-gjslint](https://npmjs.org/package/grunt-gjslint) which uses [https://github.com/jmendiara/node-closure-linter-wrapper](https://github.com/jmendiara/node-closure-linter-wrapper)
  * may want to investigate how this works, the wrapper claims to embed a specific version with local modifications.  In my mind, we should avoid embedded versions if possible.

* build - [https://npmjs.org/package/grunt-closure-compiler](https://npmjs.org/package/grunt-closure-compiler)

  * build ol.js, ol-simple.js, ol-whitespace.js (touch ol.css)

* doc - [https://npmjs.org/package/grunt-jsdoc](https://npmjs.org/package/grunt-jsdoc)
## Notes and Information

### Related issues and PRs

* Plovr-free build (@twpayne) [#456](https://github.com/openlayers/ol3/pull/456)
* use-node (@tschaub) [#804](https://github.com/openlayers/ol3/pull/804)
* build should use more robust javascript parsing (@twpayne) [#308](https://github.com/openlayers/ol3/issues/308)
* Examples and Plovr (@elemoine) [#241](https://github.com/openlayers/ol3/issues/241)

### Notes from @twpayne 

   * Plovr provides a single file download that contains a known version the compiler and the compiler library (and more). Without Plovr, we'll have to download these another way.
   * Plovr allows us to not repeat ourselves with our configurations (all our .json Plovr config files inherit frombase.json).
   * Plovr is typically faster than running the compiler's calcdeps.py and closurebuilder.py scripts, notably because it avoids JVM start-up in server mode, and that the accessing the Closure library source files packed into the Plovr JAR is much faster than seeking for the files on disk.
   * Plovr uses the compiler's Java API to invoke the compiler, which allows many more options to be set than can be set via the compiler's command line.
   * Plovr generally makes using the Closure tools much easier than using the individual scripts.
   * I think that building the examples with the compiler is an extremely useful validation step and should remain part of the integration tests.

### Replacing Plovr

These things will need to be downloaded:

* [http://closure-linter.googlecode.com/files/closure_linter-latest.tar.gz](http://closure-linter.googlecode.com/files/closure_linter-latest.tar.gz)
* [http://dl.google.com/closure-compiler/compiler-latest.zip](http://dl.google.com/closure-compiler/compiler-latest.zip)
* [http://closure-library.googlecode.com/files/closure-library-20130212-95c19e7f0f5f.zip](http://closure-library.googlecode.com/files/closure-library-20130212-95c19e7f0f5f.zip) - **or** `git clone https://code.google.com/p/closure-library/ build/closure-library`

[https://github.com/openlayers/ol3/wiki/Build-Tools-Specs](https://github.com/openlayers/ol3/wiki/Build-Tools-Specs)
