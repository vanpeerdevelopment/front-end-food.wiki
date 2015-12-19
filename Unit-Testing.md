## [Karma](http://karma-runner.github.io/0.13/index.html)
Karma is the number one JavaScript test runner developed by the AngularJS team which main purpose is to run unit tests. Karma is a test runner, not a testing framework or assertion library. You can choose which testing framework and assertions libraries you want to use in combination with Karma by configuring [plug-ins](http://karma-runner.github.io/0.13/config/plugins.html). An alternative unit test runner is [Chutzpah](https://github.com/mmanela/chutzpah).

Karma [starts a test server](http://karma-runner.github.io/0.13/intro/how-it-works.html) which will instruct all configured [browsers](http://karma-runner.github.io/0.13/config/browsers.html) to load the source and test code. Each browser then executes the tests and reports the results to the server. The test server collects and analyzes the results and notifies the developer on the command line. Karma can be configured to watch all source and test files to automatically rerun the tests in all browsers when anything changes. Both real and headless browsers can be used to run tests. By running the tests in real browsers features such as developer tools can be used, which can be useful for debugging purposes.

### [Installation](http://karma-runner.github.io/0.13/intro/installation.html)
``` bash
npm install -D karma
```

### [Configuration](http://karma-runner.github.io/0.13/config/configuration-file.html)
An initial configuration file can quickly be [initialized](http://karma-runner.github.io/0.13/intro/configuration.html) using following command.
``` bash
karma init karma.conf.js
```

* `basePath`  
The root path location used to resolve all relative paths.
* `files`  
A list of [files](http://karma-runner.github.io/0.13/config/files.html) to load in the browser. The order of the files determines the order in which the files get loaded in the browser. Multiple files matching a pattern are loaded in alphabetical order and each file is only loaded once.
* `preprocessors`  
A list of [preprocessors](http://karma-runner.github.io/0.13/config/preprocessors.html) to apply to your files before loading them in the browser. Make sure the preprocessors are installed locally using npm.
* `browsers`  
A list of [browsers](http://karma-runner.github.io/0.13/config/browsers.html) to use to run the tests. When Karma starts, it will automatically start all configured browsers.
* `frameworks`  
A list of test [frameworks](http://karma-runner.github.io/0.13/config/plugins.html) such as jasmine, mocha, qunit, ... to use. Make sure they are installed locally using npm.
* `reporters`  
A list of reporters to use. Make sure to install them using npm.
* `plugins`  
A list of [plugins](http://karma-runner.github.io/0.13/config/plugins.html) to load. Make sure the plugin is installed locally using npm.
* `port`  
The port on which the web server will be listening, default `9876`.
* `logLevel`  
Set the logging level: `config.LOG_DISABLE`, `config.LOG_ERROR`, `config.LOG_WARN`, `config.LOG_INFO`, `config.LOG_DEBUG`
* `singleRun`  
When true Karma will run all tests once and exit with code `0` or `1` depending on test failures.

### [Browsers](http://karma-runner.github.io/0.13/config/browsers.html)
To automatically start certain browsers to run your tests, add the browser you would like to use to `browsers` in `karma.conf.js`. The browser names are case sensitive, make sure to use exactly the same name as in the documentation. Karma will need a launcher for the browser in order to be able to auto-capture the browser when running the tests. Install the [Karma launcher](https://www.npmjs.com/browse/keyword/karma-launcher) using npm. I prefer to run the unit tests using [PhantomJS](http://phantomjs.org/) to avoid having a browser window open all the time during development and to avoid needing to install a real browser on Travis. 

``` bash
npm install -D phantomjs
npm install -D karma-phantomjs-launcher
```

``` js
module.exports = function configure(config) {
    config.set({
        ...
        browsers: ["PhantomJS"],
        plugins: ["karma-phantomjs-launcher"]
        ...
    });
};
```

If you forget to add the launcher to the `plugins` section you could get the following error message.

```
Can not load "PhantomJS", it is not registered!
Perhaps you are missing some plugin?
```

It is also possible to manually capture a browser. You can do this by going to the url `http://<hostname>:<port>`. This might be handy to connect the browser of your phone or tablet on the same network to Karma and run the tests on there too. It can also be useful to debug in a real browser when Karma is configured to test only in PhantomJS.

### Frameworks
You need to configure which testing `frameworks` you're using in `karma.conf.js`. The name of the framework is case sensitive so be careful. Install the according [Karma adapter](https://npmjs.org/browse/keyword/karma-adapter) using npm.

``` bash
npm install -D mocha
npm install -D karma-mocha

npm install -D chai
npm install -D sinon
npm install -D sinon-chai
# karma-sinon-chai uses fixed dependencies
# karma-chai-sinon uses peer dependencies => control over version
npm install -D karma-chai-sinon
```

``` js
module.exports = function configure(config) {
    config.set({
    	...
        frameworks: [
        	"mocha", 
        	"chai-sinon"
        ],
        plugins: [
        	"karma-mocha",
        	"karma-chai-sinon"
        ]
        ...
    });
};
```

If you don't add the adapter to the `plugins` section it is possible you get the following error message.

```
throw error('No provider for "' + name + '"!');
Error: No provider for "framework:mocha"! (Resolving: framework:mocha)
```

### Reporters
It is possible to configure custom [reporters](https://npmjs.org/browse/keyword/karma-reporter) to report the test results in a certain way. Some reporters such as [nyan](https://www.npmjs.com/package/karma-nyan-reporter) can be used to report the test results to you on the command line in a pretty or more organized way. Other reporters report the test results in a way it can be interpreted by services such as [coveralls](https://coveralls.io/) to calculate code coverage. 

By default you can choose between the `dots` and `progress` reporters. To get another output install the [reporter](https://www.npmjs.com/search?q=karma-reporter) using npm and add it to `reporters` in `karma.conf.js`.

```
npm install -D karma-mocha-reporter
```

``` js
module.exports = function configure(config) {
    config.set({
    	...
        reporters: ["mocha"],
        plugins: ["karma-mocha-reporter"]
        ...
    });
};
```

Don't forget to add the reporter to `plugins` to avoid the 	following warning.

```
Can not load "mocha", it is not registered!
Perhaps you are missing some plugin?
```

### Run Tests
To run the tests execute the following command.
``` bash
karma start <path/to/karma.conf.js>
node_modules/karma/bin/karma start <path/to/karma.conf.js> 
```
By default, Karma will look for the `karma.conf.js` file in the current directory. Some configurations defined in the configuration file can be overruled using command line options.
``` bash
karma start my.conf.js --log-level debug --single-run
```

### Troubleshooting
If karma tests seem to run very slow, make sure the Karma tab is active in the browser. Browsers give inactive tabs minimum resources.


## Karma ES2015
### [karma-babel-preprocessor](https://www.npmjs.com/package/karma-babel-preprocessor)
The `karma-babel-preprocessor` makes it possible to transpile all source and test files before executing Karma tests. This way both source and test files can be written in ES2015.

Install `karma-babel-preprocessor` using `npm` and add it to `karma.config.js` `plugins` section.

To be able to use all ES2015 features a polyfill has to be loaded. Add `node_modules/babel-polyfill/dist/polyfill.js` to the `files` section before any transpiled code. To make use of ES2015 modules a module loader has to be loaded. [SystemJS](https://github.com/systemjs/systemjs) will be used in this case. Add `bower_components/es6-module-loader/dist/es6-module-loader.src.js` and `bower_components/system.js/dist/system.src.js` to the `files` section before any transpiled code.

Add the ES2015 source (`src/app/**/*.js`) and test (`test/unit/**/*.spec.js`) files to the `files` section and transpile them using `karma-babel-preprocessor` by adding them to the `preprocessors` section.

Next configure `karma-babel-preprocessor`. Enable `moduleIds` to make SystemJS modules work, use the `babel-preset-es2015` to use all ES2015 transformers and add `transform-es2015-modules-systemjs` to make use of SystemJS instead of the default CommonJS. To generate sourcemaps set `sourceMap: "inline"`. Due to a [bug](https://phabricator.babeljs.io/T6766) in babel 6 this isn't working completely. 

At last set [`filenameRelative`](https://babeljs.io/docs/usage/options/). It is used by [`transform-es2015-modules-systemjs`](https://github.com/babel/babel/blob/master/packages/babel-plugin-transform-es2015-modules-systemjs/src/index.js) to [give modules a name](https://github.com/babel/babel/blob/master/packages/babel-core/src/transformation/file/index.js). Transform unit test file names to good short modulenames. A file located at `.../test/unit/home/home.conroller.spec.js` will have `home/home.controller.spec` as module name. In the same way source file names are transformed into module names. Make sure not to override `filename`. This option is used by `transform-es2015-modules-systemjs` to map modules to a location on the server. 

``` bash
npm install -D karma-babel-preprocessor
```

``` js
module.exports = function configure(config) {
  config.set({
      ...
      plugins: [
          "karma-babel-preprocessor"
      ],
      files: [
          "node_modules/babel-polyfill/dist/polyfill.js",
          "bower_components/es6-module-loader/dist/es6-module-loader.src.js",
          "bower_components/system.js/dist/system.src.js",
          "src/app/**/*.js",
          "test/unit/**/*.spec.js",
          "test/unit/karma.bootstrap.js"
      ],
      preprocessors: {
          "src/app/**/*.js": ["babel"],
          "test/unit/**/*.spec.js": ["babel"]
      },
      babelPreprocessor: {
          options: {
              moduleIds: true,
              presets: ["es2015"],
              plugins: ["transform-es2015-modules-systemjs"]
          },
          filenameRelative: function filename(file) {
              if(file.originalPath.indexOf("test/unit/") > -1) {
                  return file
                  		.originalPath
                  		.substring(
                  			file.originalPath.indexOf("test/unit/") + 
                  			"test/unit/".length);
              }
              return file
              		.originalPath
              		.substring(
              			file.originalPath.indexOf("src/app/") + 
              			"src/app/".length);
          }
      },	
      ...
  });
};
```

Using this configuration all source and test code can be written in ES2015. All code will be transpiled to ES5 and modules will be converted into SystemJS modules before Karma loads it into a browser. There is only one small problem with this configuration, no single test will run. Normally Karma runs its test by loading all scripts defined in the `files` section in a browser. This way all tests are executed and the results are reported to the Karma server. But by using SystemJS all scripts are handled as modules and the only thing the transpiled code does when executed is registering the entire script with SystemJS as shown below.

``` js
System.register("home/home.controller.spec", ["home/home.controller"], 
function (_export) {
    var HomeController;
    return {
        setters: [function (_homeHomeController) {
            HomeController = _homeHomeController.default;
        }],
        execute: function () {
            describe("HomeController", function () {
                var homeController = undefined;
                beforeEach(function () {
                    return homeController = new HomeController();
                });
                describe("#activate()", function () {
                    return it("should initialize title", function () {
                        homeController.activate();
                        homeController.title.should.equal("Front End Food");
                    });
                });
            });
        }
    };
});
```

To execute the actual test code the module has to be [manually imported](https://github.com/angular/angular/blob/master/test-main.js). This is achieved by loading `test/unit/karma.bootstrap.js` after all source and test code is loaded and all modules are registered with SystemJS. The script will first disable the automatic startup of Karma. Next it will import all test files using SystemJS. It will wait until all test files are entirely loaded and then start Karma.

``` js
/* test/unit/karma.bootstrap.js */

(function bootstrapKarma() {
    function disableKarmaAutoStartUp() {
        __karma__.loaded = function noop() {};
    }

    function importTestFiles() {
        return Object.keys(__karma__.files)
            .filter(function hasProperty(filePath) {
                return __karma__.files.hasOwnProperty(filePath);
            })
            .filter(function isTestFile(filePath) {
                return (/^\/base\/test\/unit\/(.*).spec.js$/).test(filePath);
            })
            .map(function toTestName(filePath) {
                return filePath.match(/^\/base\/test\/unit\/(.*).js$/)[1];
            })
            .map(function importModule(testModuleName) {
                return System.import(testModuleName);
            });
    }

    function startKarma(importTestFilePromises) {
        Promise
            .all(importTestFilePromises)
            .then(
                function onSuccess() {
                    __karma__.start();
                },
                function onError(error) {
                    __karma__.error(error.stack || error);
                });
    }

    disableKarmaAutoStartUp();
    startKarma(importTestFiles());
})();
```

### [gulp-babel](https://www.npmjs.com/package/gulp-babel)
Instead of transpiling all source and test code using `karma-babel-preprocessor` it is also possible to use `gulp-babel` during the gulp build to do this. This way all transpiling happens in one single place, the gulpfile. It also makes the Karma configuration much shorter and easier. The tests will now test exactly the code that will go to production.

Before starting the test as part of the build first transpile the source and test code and process the vendor libraries. Next start a Karma server with your configuration file.

``` js
/* global __dirname */

import gulp from "gulp";
import sourceMaps from "gulp-sourcemaps";
import babel from "gulp-babel";
import karma from "karma";

gulp.task("build", ["build:app", "build:vendor"], testSingleRun);
gulp.task("build:app", ["build:app:src", "build:app:test"]);

gulp.task("build:app:src", () => {
    return gulp
        .src(["src/app/**/*.js"])
        .pipe(sourceMaps.init())
        .pipe(babel({
            moduleIds: true,
            presets: ["es2015"],
            plugins: ["transform-es2015-modules-systemjs"]
        }))
        ...
        .pipe(sourceMaps.write("./"))
        .pipe(gulp.dest("./dist/src/app/"));
});

gulp.task("build:app:test", () => {
    return gulp
        .src(["test/unit/**/*.spec.js"])
        .pipe(sourceMaps.init())
        .pipe(babel({
            moduleIds: true,
            presets: ["es2015"],
            plugins: ["transform-es2015-modules-systemjs"]
        }))
        ...
        .pipe(sourceMaps.write("./"))
        .pipe(gulp.dest("./dist/test/unit/"));
});

gulp.task("build:vendor", [...]);

let testSingleRun = test(true);
let test = singleRunEnabled => {
    return callback => {
        new karma.Server({
            configFile: `${__dirname}/test/unit/karma.conf.js`,
            singleRun: singleRunEnabled
        },
        callback)
        .start();
    };
};
```

The configuration file is now much simpler. `polyfill`, `es6-module-loader` and `system.js` are loaded from the `dist` folder to be able to use all ES2015 features and modules. Next all gulp transpiled source and test modules residing in the `dist` folder are loaded in the `files` section. Also all sourcemaps are loaded to be able to debug tests in the browser. Make sure to set `included` to false, this way the sourcemaps aren't loaded using a `<script>` tag. Loading sourcemaps as scripts would lead to errors since a sourcemap is just JSON not JavaScrip code. Due to a [bug](https://phabricator.babeljs.io/T6766) in babel 6 sourcemaps aren't working as they should. 

``` js
/* global module*/

module.exports = function configure(config) {
    config.set({
        ...
        files: [
            "dist/src/vendor/polyfill.min.js",
            "dist/src/vendor/es6-module-loader.min.js",
            "dist/src/vendor/system.min.js",
            "dist/src/app/**/*.js",
            "dist/test/unit/**/*.spec.js",
            {
                pattern: "dist/**/*.js.map",
                watched: false,
                included: false
            },
            "test/unit/karma.bootstrap.js"
        ],
        ...
    });
};
```

At last `test/unit/karma.bootstrap.js` is loaded to import all test modules and to execute all test code inside them. This is the same as for the `karma-babel-preprocessor` configuration. The only difference is that the test files are now located in `/base/dist/test/unit/**/*.spec.js` instead of in `/base/test/unit/**/*.spec.js`. This needs to be taken into account in the `isTestFile` and `toTestName` functions.

### [ngAnnotate](https://github.com/olov/ng-annotate)
When all source and test files are processed by gulp, they probably also passed through `ngAnnotate` to automatically annotate AngularJS dependency injections. `ngAnnotate` will transform a function into an array containing the names of the injected dependencies and the function itself.

``` js
/* app.config.js - original */

$compileProvider => {
    "ngInject";
    $compileProvider.debugInfoEnabled(false);
}
```
``` js
/* app.config.js - annotated, uglified, ... */

["$compileProvider",function(e){"ngInject";e.debugInfoEnabled(!1)}]
```

When importing a function that has passed through this pipe, it won't just return the function itself but the array. When not taking this into account during unit tests a test error will be reported which at first isn't very clear.

``` js
/* app.config.spec.js */

import disableDebugInfo from "app.config";

describe("disableDebugInfo", () => {
    it("should disable debug info", () => {
    		...
        disableDebugInfo(compileProvider);
        ...
    });
});
```

``` bash
TypeError: 
  '$compileProvider,function (e) {"ngInject";e.debugInfoEnabled(!1);}'
  is not a function (evaluating 'disableDebugInfo(compileProvider)')
```

The cause is that the imported `disableDebugInfo` is an array, not just a function. The function that should be tested here is the last item in the array. So the problem can be solved by getting this last item and testing that. 

``` js
/* app.config.spec.js */

import ngDeannotate from "util/testutil";
import disableDebugInfo from "app.config";

describe("disableDebugInfo", () => {
    		...
        ngDeannotate(disableDebugInfo)(compileProvider);
        ...
    });
});
```

``` js
/* util/testutil.js */

export default ngAnnotated => ngAnnotated.slice(-1)[0];
```

## [Mocha](http://mochajs.org/)
Mocha is a testing framework which can be used in combination with Karma and Protractor to write your tests in a behavior driven development (BDD) style.

### [QUnit vs Jasmine vs tape vs Mocha](http://www.techtalkdc.com/which-javascript-test-library-should-you-use-qunit-vs-jasmine-vs-mocha/)
Several other testing frameworks exist, all with their own set of pros and cons. A code comparison can be found [here](https://github.com/thegrtman/javascript-test-framework-comparison).

#### [QUnit](https://qunitjs.com/)
QUnit is the oldest testing library of the four listed here. As mentioned in [this post](http://www.techtalkdc.com/which-javascript-test-library-should-you-use-qunit-vs-jasmine-vs-mocha/) it has quite a large userbase and good support but lacks some other things such as a fluent syntax, easy configuration, easy asynchronous testing, ... It is also hard to use in combination with assertion libraries.

#### [Jasmine](http://jasmine.github.io/)
Jasmine is the most used [behavior driven](http://jasmine.github.io/2.3/introduction.html#section-Standalone_Distribution) testing framework. It's easy to configure and has a nice fluent api. Using 3rd party libraries is possible but not really necessary because the built-in [assertions](http://jasmine.github.io/2.3/introduction.html#section-Expectations) and [spies](http://jasmine.github.io/2.3/introduction.html#section-Spies) are quite good. As of version 2 it also better supports testing [asynchronous functions](http://jasmine.github.io/2.3/introduction.html#section-Asynchronous_Support).

#### [Tape](https://github.com/substack/tape)
I came across Tape when reading [this article](https://medium.com/javascript-scene/why-i-use-tape-instead-of-mocha-so-should-you-6aa105d8eaf4#.xrht5vbly) which advocates using tape instead of Mocha. Tape is a really lightweight testing framework.

#### [Mocha](http://mochajs.org/)
Mocha is one of the newer BDD testing frameworks. It's similar to Jasmine. It can also be used with Karma and Protractor. But it doesn't have built-in assertions or spies. Instead you can configure which libraries you want to use.

Mocha is being used in this project as testing framework because it looks pretty promising, easy to configure, has a nice fluent API and good support for testing asynchronous functions. I also quite like the separation of concerns. It just focuses on being a testing framework. Use Karma as test runner to configure which browser to run your tests in, which preprocessing to do, which reporting to provide. Use Mocha as a testing framework supporting you in writing nice behavior driven tests. Use an assertion library such as Chai to write your expectations and use a spying library such as Sinon to provide mocking.

### Installation
``` bash
npm install -D mocha
```

## [Chai](http://chaijs.com/)
Many different assertion libraries can be used in combination with Mocha. The only requirement Mocha has for an assertion library is that it throws an error when an assertion fails.

### Alternatives
* [Should.js](http://shouldjs.github.io/)
	- Syntax: should
	- Decent userbase
	- `a.should.be.eql(b);`
* [expect.js](https://github.com/Automattic/expect.js)
	- Syntax: expect
	- Decent userbase
	- `expect(a).to.eql(b)`
* [better-assert](https://github.com/tj/better-assert)
	- Syntax: assert
	- Small userbase
	- `assert(a === b`)
* [Unexpected](http://unexpected.js.org/)
	- Syntax: expect
	- Small userbase
	- `expect(a, 'to be', b)`
* [Chai](http://chaijs.com/)
	- Syntax: should, expect, assert
	- Huge userbase

My personal preference when writing behavior driven tests is the should syntax. It exactly expresses what you want to test.

``` js
describe('Array', () => {
  describe('#indexOf()', () => {
    it('should return -1 when the value is not present', () => {
    	[1, 2, 3].indexOf(5).should.equal(-1);
    });
  });
});
```

In this project Chai with [should syntax](http://chaijs.com/api/bdd/) will be used. Chai is the most popular and active assertion library with a nice fluent api and a huge set of extra [plug-ins](http://chaijs.com/plugins). 

### Installation
``` bash
npm install -D chai
```

## [Sinon](http://sinonjs.org/)
Sinon provides spies, mocks and stubs fore JavaSript tests.

### Installation
``` bash
npm install -D sinon
```

### Usage
When just installing Sinon it is not possible to use the Chai should syntax to express your assertions. The normal syntax is as follows.

``` js
sinon.assertCalledWith(mySpy, "foo");
```

You could express his using Chai should syntax as follows.

``` js
mySpy.calledWith("foo").should.be.ok;
```

But that looks a bit weird. It is better to use the [sinon-chai](http://chaijs.com/plugins/sinon-chai) plugin. Then it is possible to write your test as follows.

``` js
mySpy.should.have.been.calledWith("foo");
```

## [Style Checking and Linting](https://github.com/vanpeerdevelopment/front-end-food/wiki/Style-Checking-and-Linting)
Make sure to also lint your test files, after all it's also code you need to maintain. Linting tests might catch some silly mistakes which could lead to bad tests. You can add an `.eslintrc` configuration file in the test folder to overwrite or add some specific linting configuration for tests.

## Links
* [Full spectrum testing with AngularJS and Karma](http://www.yearofmoo.com/2013/01/full-spectrum-testing-with-angularjs-and-karma.html)
* [Client Side Testing with Mocha and Karma](https://sean.is/writing/client-side-testing-with-mocha-and-karma/)
* [Testing AngularJS ES 6](https://medium.com/@tomastrajan/proper-testing-of-angular-js-applications-with-es6-modules-8cf31113873f#.bkapcj56k)
* [John Papa's Style Guide](https://github.com/johnpapa/angular-styleguide#testing)
* [Unit Testing](http://slides.com/bahmutov/ng-describe#/)
* [ngDescribe](https://github.com/kensho/ng-describe)
