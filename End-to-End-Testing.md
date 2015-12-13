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


## [Style Checking and Linting](https://github.com/vanpeerdevelopment/front-end-food/wiki/Style-Checking-and-Linting)
Make sure to also lint your end-to-end test files. You can add an `.eslintrc` configuration file in the test folder to overwrite or add some specific linting configuration for tests.
