One of the hard things about developing web applications is that they will used in a very wide range of browsers, browser versions and platforms. It is very hard to continuously check compatibility. A good way to check whether the application is at least compatible with a certain set of browsers is by running all automated tests against this set of browsers. But installing all those browsers locally or on the continuous integration server isn't fun. And what about browsers for different platforms or even mobile devices? How to install those?

This is where services such as [Sauce Labs](http://saucelabs.com) and [BrowserStack](https://www.browserstack.com/) come into play. They provide a [wide range](https://saucelabs.com/platforms/) browsers and browser versions on several platforms and devices. By using these services and integrating with them it isn't necessary anymore to  install all those browsers yourself.

My favorite service is Sauce Labs because it is totally free for [open source](https://saucelabs.com/opensauce/) projects and since it has very good integration with [Travis](https://docs.travis-ci.com/user/sauce-connect/), [Karma](https://www.npmjs.com/package/karma-sauce-launcher) and Protractor. All you need to do to get yourself a free account is sign up with your GitHub account and give a short description of your open source project. In return you get unlimited testing minutes on 5 parallel vm's.


## [karma-sauce-launcher](https://www.npmjs.com/package/karma-sauce-launcher)
When running unit tests locally it is interesting to run them using [PhantomJS](http://phantomjs.org/). This way the local build is not dependent on certain browsers being installed. But in reality the JavaScript code won't be executed in PhantomJS, but in real browsers. So it is safer to run unit tests in those real browsers. To make sure all unit tests are executed in real browsers, the continuous integration server will integrate with Sauce Labs and run the unit tests across a set of different browsers. To get it all working following [blog post](https://blog.codecentric.de/en/2014/11/testing-javascript-karma-and-saucelabs/) and the [`karma-sauce-launcher`](https://www.npmjs.com/package/karma-sauce-launcher) documentation are good starting points.

As a first step install `karma-sauce-launcher`.
``` bash
npm install -D karma-sauce-launcher
```

Now a karma configuration file for executing all tests on Sauce Labs needs to be created. It will be very similar to the local configuration file. To avoid duplicating all configuration, extract the common configuration in a separate file. All defaults are configured in this file. It is possible to adapt or extend this default configuration with the provided builder API.

``` js
/* karma.common.config.js */

module.exports = function KarmaConfigBuilder() {
    this.commonConfig = {
        basePath: "...",
        files: [...],
        browsers: [],
        frameworks: [...],
        reporters: [...],
        plugins: [...],
        port: 9876
    };

    this.withBrowsers = function withBrowser(browsers) {
        this.commonConfig.browsers = 
        	this.commonConfig.browsers.concat(browsers);
        return this;
    };

    this.withCustomLaunchers = function withCustomLaunchers(launchers) {
        this.commonConfig.customLaunchers = launchers;
        return this;
    };

    this.withSauceLabsConfig = function withSauceLabsConfig(config) {
        this.commonConfig.sauceLabs = config;
        return this;
    };

    this.withReporter = function withReporter(reporter) {
        this.commonConfig.reporters.push(reporter);
        return this;
    };

    this.withPlugin = function withPlugin(plugin) {
        this.commonConfig.plugins.push(plugin);
        return this;
    };    

    this.withConcurrency = function withConcurrency(concurrency) {
        this.commonConfig.concurrency = concurrency;
        return this;
    };

    this.withCaptureTimeout = function withCaptureTimeout(timeout) {
        this.commonConfig.captureTimeout = timeout;
        return this;
    };

    this.build = function build() {
        return this.commonConfig;
    };
};
```

Next add a karma configuration for Sauce Labs which imports the common configuration as a base configuration.

1. Configure all browsers the unit tests should be executed in.
2. Configure the [custom launchers](https://www.npmjs.com/package/karma-sauce-launcher#customlaunchers-config-properties) for all defined browsers.
3. Configure Sauce Labs [options](https://www.npmjs.com/package/karma-sauce-launcher#saucelabs-config-properties-shared-across-all-browsers). 
	1. The access key will be available on Travis as a secure environment variable. 
	2. `startConnect` is disabled since Travis will set up the [Sauce Connect](https://wiki.saucelabs.com/display/DOCS/Using+Sauce+Connect+for+Testing+Behind+the+Firewall+or+on+Localhost) tunnel. The tunnel makes it possible for the Sauce Labs browsers to connect to the Karma server running on Travis.
	3. The `build` option will be used to group all tests executed in the different browsers in the Sauce Labs dashboard.
	4. The `testName`will be used as the name to group all unit tests per browser.
	5. The `tunnelIdentifier` is the id for the Sauce Connect tunnel which will be used.
4. The Sauce Labs reporter will make sure the Karma server will report the test results to Sauce Labs.
5. Include the `karma-sauce-launcher` plugin.
6. Concurrency is set at 5, this is the maximum concurrent vm's available with a free account on Sauce Labs.
7. The browser capture timeout is increased to give the Sauce Labs browsers time to connect with the Karma server.

``` js
/* karma.ci.config.js */

var KarmaConfigBuilder = require("./karma.common.config");

var browsers = {
    launchers: {
        sauceLabsChrome45Linux: {
            base: "SauceLabs",
            browserName: "chrome",
            version: "45",
            platform: "Linux"
        },
        ...
    },
    names: function names() {
        return Object.keys(this.launchers);
    }
};

var sauceLabsConfig = {
    username: process.env.SAUCE_USERNAME,
    accessKey: process.env.SAUCE_ACCESS_KEY,
    startConnect: false,
    build: `<project name> (Travis #${process.env.TRAVIS_BUILD_NUMBER})`,
    testName: "<project name> Unit Tests",
    tunnelIdentifier: process.env.TRAVIS_JOB_NUMBER
};

module.exports = function configure(config) {
    config.set(
        new KarmaConfigBuilder()
            .withBrowsers(browsers.names())					// (1)
            .withCustomLaunchers(browsers.launchers)		// (2)
            .withSauceLabsConfig(sauceLabsConfig)			// (3)
            .withReporter("saucelabs")						// (4)
            .withPlugin("karma-sauce-launcher")				// (5)
            .withConcurrency(5)								// (6)
            .withCaptureTimeout(200000)						// (7)
            .build());
};
```
  
Next the `gulpfile` has to be adapted to use the correct Karma configuration file locally and on CI. When running on Travis the environment variable `CI` will be true. This can be used to identify on which environment the build is being executed.

``` js
import gulp from "gulp";
import karma from "karma";

let karmaConfigFile = () => {
    if(process.env.CI) {
        return `${__dirname}/test/unit/config/karma.ci.config.js`;
    }
    return `${__dirname}/test/unit/config/karma.local.config.js`;
};

let unitTest = (singleRun, callback) => {
    new karma.Server(
        {
            configFile: karmaConfigFile(),
            singleRun
        },
        callback)
    .start();
};

gulp.task("test:unit", callback => {
    unitTest(true, callback);
});
```

As a last step make sure to make `SAUCE_USERNAME` and `SAUCE_ACCESS_KEY` environment variables available during the Travis build by adding it to `.travis.yml` as a [secure environment variable](https://github.com/vanpeerdevelopment/front-end-food/wiki/Travis-CI#encrypting-variables). Also enable the Sauce Connect addon which will use those environment variables to set up a tunnel between Travis and Sauce Labs.

``` yml
...
addons
    sauce_connect: true
env:
    global:
    	- SAUCE_USERNAME=vanpeerdevelopment
        - secure: "..."
...
```

## [Protractor](http://www.protractortest.org/#/server-setup#remote-selenium-server)
* Extract common protractor config in separate file (code)
* configure saucelabs
	- withSauceUsername
	- withSauceAccessKey
	- sauceSeleniumAddress defaults to ondemand.saucelabs.com:80/wd/hub, port 80 is ok because sauce connect tunnel on travis will be listening on this port and forwarding traffic to sauce connect selenium server
	- add capabilities
		+ browsername, version, os
		+ build: used to group all tests executed in the different browsers in the Sauce Labs dashboard
		+ name for the e2e test group for a browser
		+ tunnelidentifier for the sauce connect tunnel
	- maxSessions 5
* Update gulpfile to select correct configfile (code)
* Make sure SAUCE_USERNAME and SUACE_ACCESS_KEY are available as env vars on travis (code)
* Manually set up the sauce connect tunnel with travis, protractor won't do this on itself like karma-sauce-launcer does by default, make sure to disable autostartup for karma now
	addons:
	  sauce_connect: true
* testing on mobile not yet supported for protractor https://github.com/angular/protractor/blob/master/docs/mobile-setup.md

* http://www.protractortest.org/#/server-setup#remote-selenium-server
* https://support.saucelabs.com/customer/portal/articles/2029412-running-protractor-tests-on-sauce-labs
* http://dev.topheman.com/setup-travis-ci-saucelabs-for-protractor/
* https://docs.travis-ci.com/user/sauce-connect/
