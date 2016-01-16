## [Protractor](https://angular.github.io/protractor/#/)
Protractor is an end-to-end testing framework for AngularJS applications. It can be used to write tests which use your application in a browser like a real user would do.

Protractor is build on top of [WebDriverJS](https://github.com/SeleniumHQ/selenium/wiki/WebDriverJs) and uses it to interact with your application in the browser. WebDriverJS will send commands to a [Selenium](http://docs.seleniumhq.org/docs/03_webdriver.jsp) server using the WebDriver API. This Selenium server can either run [locally or remotely](http://www.protractortest.org/#/server-setup). The server will instruct the configured [browsers](http://www.protractortest.org/#/browser-setup) to execute the command and  will communicate with the browsers using browser drivers. In the end the Selenium server will report the results back to protractor.

```
  protractor                      selenium                         Browser
              <-(WebDriver API)->          <-(Wire Protocol)->  
  WebDriverJS				       Server                      Browser Driver
```

WebDriverJS's API is entirely asynchronous. Every function returns a promise that eventually resolves. So to be sure all functions are executed in order all protractor function calls would have to be chained together with `then`.

``` js
describe("Protractor", () => {
    it("chaining with then", () => {
        browser.get("http://localhost:8080")
        	.then(() => element(by.id("go-to-gallery")).click())
        	.then(() => element(by.binding("title")).getText())
        	.then(title => expect(title).to.equal("Front End Food"));
    });
});
```

To avoid this kind of `then` chaining which makes the tests harder to read, WebDriverJS internally uses a [promise manager](http://www.protractortest.org/#/control-flow) to coordinate the execution of all commands. All commands are stored in a queue and each task is only executed once the previous task has finished. This functionality is provided by the [`ControlFlow`](https://github.com/SeleniumHQ/selenium/wiki/WebDriverJs#control-flows) class. This results in much cleaner tests.

``` js
describe("Protractor", () => {
    it("chaining not necessary", () => {
        browser.get("http://localhost:8080");
        element(by.id("go-to-gallery")).click();
        expect(element(by.binding("title")).getText())
        			.to.eventually.equal("Front End Food");
    });
});
```

### [Installation](http://www.protractortest.org/#/protractor-setup)
Protractor can be installed using npm. When protractor is installed both the `protractor` as the `webdriver-manager` commands are available. The `protractor` command is used to execute end-to-end tests. `webdriver-manager` can be used to install the Selenium server and browser drivers. Execute `webdriver-manager update` to install the latest versions of Selenium server and the chrome driver. Selenium server is a Java application so to be able to start the Selenium server make sure to first install Java. Starting the server can be done with `webdriver-manager start`.

``` bash
npm install -D protractor
node_modules/protractor/bin/webdriver-manager update

sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
node_modules/protractor/bin/webdriver-manager start
```

Manually updating webdriver after installing protractor with `npm` is easy to forget. To avoid having to do this manually every time a clean `npm install`is done you can add the update as a `postinstall` script to `package.json`. This way webdriver will be updated automatically after doing `npm install`.

``` json
"scripts": {
	"postinstall": "node_modules/protractor/bin/webdriver-manager update"
}
```

### [Configuration](https://github.com/angular/protractor/blob/master/docs/referenceConf.js)
* `seleniumAddress`  
The address of a running Selenium server to connect to.
* `seleniumServerJar`  
Location of the standalone Selenium server jar file, relative to the location of the configuration file. The Selenium server will be started automatically when protractor runs.
* `specs`  
An array of file patterns relative to the configuration file location test files.
* `exclude`  
An array of file patterns to exclude from `specs`.
* `capabilities`  
Defines the browser to use to run the tests against, identified by the `browserName` field.
* `multiCapabilities`  
An array of capabilities to run the tests against.
* `baseUrl`  
This url will be used as base when calling `browser.get` with a relative path.
* `onPrepare`  
A callback function called once protractor is ready and available, and before the specs are executed. Can be used to do some setup or import some libraries before staring the tests. Other interesting hooks are `beforeLaunch`, `onComplete`, `onCleanUp` and `afterLaunch`.
* `params`  
This object will be accessible during tests as `browser.params`.
* `framework`  
The test framework to use.
* `mochaOpts`  
The [options](http://mochajs.org/) to use for Mocha.
    

### [Frameworks](http://www.protractortest.org/#/frameworks)
Protractor supports both [Jasmine](http://jasmine.github.io/) and [Mocha](http://mochajs.org/) as testing frameworks. Jasmine is the default. Mocha can be used in combination with the [chai as promised](http://chaijs.com/plugins/chai-as-promised) assertion library. This assertion library makes the asynchronous nature of the tests very visible by using following syntax.

``` js
expect(myElement.getText()).to.eventually.equal('some text');
```

To use Mocha, install `mocha`, `chai` and `chai-as-promised.`

``` bash
npm install -D mocha
npm install -D chai
npm install -D chai-as-promised
```

Next configure `chai` to use `chai-as-promised` in test files and configure protractor to use the Mocha testing framework.

``` js
var chai = require('chai');
var chaiAsPromised = require('chai-as-promised');

chai.use(chaiAsPromised);
var expect = chai.expect;
```

``` js
/* protractor.conf.js */
exports.config = {
	...
    framework: "mocha",
    mochaOpts: {
 		reporter: "spec",
  		slow: 3000,
  		timeout: 5000
	},
    ...
};
```

### [Run Tests](http://www.protractortest.org/#/tutorial)
1. Start the application  
`gulp dev`
2. Start Selenium server
	1. manually  
	`node_modules/protractor/bin/webdriver-manager start`
	2. automatically by setting `seleniumServerJar` in configuration file
3. Run protractor  
`node_modules/protractor/bin/protractor protractor.conf.js`

### [Debugging](http://www.protractortest.org/#/debugging)
You can add `browser.pause()` in your end-to-end test to activate the debugger. By pressing `c` in the debugger protractor will move forward one task. It is also possible to enter interactive mode by pressing `repl`. This way you can send commands to WebDriver. Make sure to set [timeouts](http://www.protractortest.org/#/timeouts) high enough while debugging.

### [API](http://www.protractortest.org/#/api)
* `browser`: used for navigation and page-wide information
* `element`: a function to find elements on a webpage
* `by`: [location](http://www.protractortest.org/#/locators) function used in combination with `element` to search elements
* `protractor`: contains static classes and variables such as special keys


## Protractor ES2015
### Transpiling
Transpile all end-to-end JavaScript code with Babel using SystemJS as module system. When all code is transpiled it is concatenated in one big file and written to the `dist` folder.

``` js
import gulp from "gulp";
import babel from "gulp-babel";
import concat from "gulp-concat";

gulp.task("build:app:test:e2e", () => {
    return gulp
        .src("test/e2e/**/*.js")
        .pipe(babel({
            moduleIds: true,
            presets: ["es2015"],
            plugins: ["transform-es2015-modules-systemjs"]
        }))
        .pipe(concat("e2e.js"))
        .pipe("dist/test/e2e/");
});
```

### Module Loading
After transpiling, all end-to-end JavaScript code is converted to ES5. To be able to run this transpiled code you need to load the `babel-polyfill`. Transpiling the code wrapped all test code with `system.register`. To be able to execute `e2e.js` you need to first load `es6-module-loader` and `system.js`. Now it is possible to execute `e2e.js`. The only thing this will do is register all the files together with their `imports` and `exports` with SystemJS. Loading all those files before running the protractor tests can be done using the `onPrepare` hook. With the NodeJs `require` function you can synchronously import the necessary files.

If `multiCapabilities` are being run the `onPrepare` will be executed for each capability before the tests are executed. This is an important difference with the `beforeLaunch` hook. This hook will only be executed once. Loading the libraries should be done for each capability, otherwise the tests will fail.

``` js
/* protractor.conf.js */

exports.config = {
	...
    onPrepare: function onPrepare() {
        require("dist/src/vendor/polyfill.min.js");
        require("dist/src/vendor/es6-module-loader.min.js");
        require("dist/src/vendor/system.min.js");
        require("dist/test/e2e/e2e.js");
    },
    ...
};
```

### Running the Tests
Now that all protractor test code is transpiled and registered with SystemJS, the tests themselves need to be executed. This can be done by loading one `protractor.bootstrap.js` file which will bootstrap all other test files. The bootstrap file will `import` all end-to-end test files with SystemJS. This will return a promise for each test file which will resolve once the test is entirely executed. To wait until all tests finish before ending the bootstrap script, all test promises are collected using `Promise.all` and this combined promise is returned. Mocha's [asynchronous support](http://mochajs.org/#asynchronous-code) will automatically wait for the promise to resolve before stopping the bootstrap script.

``` js
/* protractor.conf.js */

exports.config = {
	...
    specs: ["protractor.bootstrap.js"],
    ...
};
```

```js 
/* protractor.bootstrap.js */

describe("protractor", function() {
    it("should bootstrap", function() {
        return Promise.all([
            System.import("spec/e2e.spec")
        ]);
    });
});
```

### Page Objects
To make the tests really readable you can make use of the [page object pattern](https://github.com/SeleniumHQ/selenium/wiki/PageObjects). Each page in the application is represented by a [page class](http://www.protractortest.org/#/page-objects) which will provide all actions and assertions possible on this page.

``` js
import HomePage from "page/home.page";

describe("Application", () => {
    it("should have a title", () => {
        HomePage
            .open()
            .assertBrowserTitle();
    });
});
```

``` js
/* page/home.page.js */

import expect from "config/chai.config";

export default class HomePage {

    constructor() {
        browser.get("");
    }

    assertBrowserTitle() {
        expect(browser.getTitle()).to.eventually.equal("Front End Food");
        return this;
    }

    static open() {
        return new HomePage();
    }
}
```

### Chai Configuration
As mentioned in the frameworks section it is possible to use Mocha as testing framework in combination with `chai-as-promised`. To do this you need to configure `chai` to use `chai-as-promised` and use the resulting `expect` function as assertion function. To avoid needing to do this in every test file it is possible to create a separate configuration file for this and export the resulting `expect` function. Now it can be imported wherever necessary without duplicating the configuration.

``` js
/* config/chai.config.js */

let chai = require("chai");
let chaiAsPromised = require("chai-as-promised");

chai.use(chaiAsPromised);
export default chai.expect;
```


## [$timeout](http://www.protractortest.org/#/system-setup)
When the tests start Protractor asks Angular to wait for the current page to be [synchronized](https://github.com/angular/protractor/blob/master/docs/timeouts.md). It will wait until all `$http` requests and `$timeout`s are completed. If the Angular application continuously polls using `$http` or `$timeout` the tests will timeout because the page never is synchronized. This problem for instance occurs when using [material Angular](https://material.angularjs.org).

```
Error: done() invoked with non-Error: Timed out waiting for Protractor to 
synchronize with the page after 11 seconds. Please see 
https://github.com/angular/protractor/blob/master/docs/faq.md. 
The following tasks were pending: $timeout: function (){a=n,e.apply(d,c)}
```

This problem can be solved by [ignoring page synchronization](http://stackoverflow.com/questions/29966816/are-there-any-issues-using-angular-material-with-protractor-for-e2e-testing) by adding `browser.ignoreSynchronization = false` to the protractor configuration in the `onPrepare` block. It is possible actions will now be performed on pages while they're not yet completely loaded.

``` js
/* protractor.conf.js */

exports.config = {
	...
    onPrepare: function onPrepare() {
        ...
        browser.ignoreSynchronization = true;
    },
    ...
};
```

## Disable Animations
To speed up the end-to-end tests [animations can be disabled](https://github.com/angular/angular.js/blob/master/protractor-shared-conf.js). This can be done by adding an [extra Angular module](http://angular.github.io/protractor/#/api?view=Protractor.prototype.addMockModule) which will disable animations in the protractor configuration.

``` js
/* protractor.conf.js */

exports.config = {
	...
    onPrepare: function onPrepare() {
        ...
     	let disableNgAnimate = () =>
      		angular
      			.module('disableNgAnimate', [])
      			.run(['$animate', function($animate) {
        			$animate.enabled(false);
      			}]);
    	browser.addMockModule('disableNgAnimate', disableNgAnimate);
    },
    ...
};
```


## [Style Checking and Linting](https://github.com/vanpeerdevelopment/front-end-food/wiki/Style-Checking-and-Linting)
Make sure to also lint your end-to-end test files. You can add an `.eslintrc` configuration file in the test folder to overwrite or add some specific linting configuration for tests.
