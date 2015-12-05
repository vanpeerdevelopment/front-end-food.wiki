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
