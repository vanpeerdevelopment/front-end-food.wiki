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
import gutil from "gulp-util";
import karma from "karma";

let karmaConfigFile = () => {
    if(gutil.env.CI) {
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

As a last step make sure to make `SAUCE_USERNAME` and `SAUCE_ACCESS_KEY` environment variables available during the Travis build by adding it to `.travis.yml` as a [secure environment variable](https://github.com/vanpeerdevelopment/front-end-food/wiki/Travis-CI#encrypting-variables). Also enable the Sauce Connect addon which will use those environment variables to set up a tunnel between Travis and Sauce Labs. This tunnel makes it possible for Sauce Labs to connect to the Karma server started on Travis.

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
Next to running your unit tests against a set of real browser, it is at least equally important to run all end-to-end tests in a variety of browsers and platforms. Protractor comes [out of the box](http://www.protractortest.org/#/server-setup#remote-selenium-server) with Sauce Labs support.

Locally protractor will still run against a locally installed browser. On the continuous integration environment the tests will be executed on a variety of Sauce Labs browsers. Two different configuration files are necessary for both environments. To avoid configuration duplication, the common parts are extracted in a separate file. This common configuration will provide a builder API using which it is possible to adapt or extend the configuration.

``` js
/* protractor.common.config.js */

module.exports = function ProtractorConfigBuilder() {
    this.commonConfig = {
        framework: "...",
        onPrepare: function onPrepare() {...},
        specs: [...]
    };

	this.withSauceUsername = function withSauceUsername(username) {
        this.commonConfig.sauceUser = username;
        return this;
    };

    this.withSauceAccessKey = function withSauceAccessKey(accessKey) {
        this.commonConfig.sauceKey = accessKey;
        return this;
    };

    this.withCapabilities = function withCapabilities(capabilities) {
        this.commonConfig.multiCapabilities = capabilities;
        return this;
    };

    this.withMaxSessions = function withMaxSessions(nbSessions) {
        this.commonConfig.maxSessions = nbSessions;
        return this;
    };

    this.build = function build() {
        return this.commonConfig;
    };
};
```

Next add a protractor configuration file for the continuous integration environment which will [integrate with Sauce Labs](https://support.saucelabs.com/customer/portal/articles/2029412-running-protractor-tests-on-sauce-labs). It will be based on the common configuration file.

1. The user name of the Sauce Labs account to run the tests with, available on Travis as an environment variable.
2. The access key of the Sauce Labs account to run the tests with, available on Travis as a secure environment variable.
3. Configure all the browsers to execute the tests in. Mobile browsers [aren't supported](https://github.com/angular/protractor/blob/master/docs/mobile-setup.md) yet by Protractor.
  1. `browserName`, `version` and `os` identify the browser environment.
  2. The `name` will be used as the name to group all end-to-end tests per browser.
  3. The `build` option will be used to group all tests executed in the different browsers in the Sauce Labs dashboard. Use the same name as for the unit tests to group all tests of one build together.
  4. The `tunnelIdentifier` is the id for the Sauce Connect tunnel which will be used. The tunnel will be [started by Travis](https://docs.travis-ci.com/user/sauce-connect/). Sauce Labs will use the tunnel to connect to he local web server running on Travis.
4. The `maxSessions` option defines how many browsers will be tested in parallel.
5. The `sauceSeleniumAddress` option is not set explicitly since this defaults to `ondemand.saucelabs.com:80/wd/hub`.  This is ok because the Sauce Connect tunnel will be listening on this port and forwarding traffic the selenium server on Sauce Connect.

``` js
/* protractor.ci.config.js */

var ProtractorConfigBuilder = require("./protractor.common.config");

var capabilities = [{
    "browserName": "chrome",
    "version": "45",
    "os": "Linux",
	"name": "<project name> E2E Tests",
    "build": `<project name> (Travis #${process.env.TRAVIS_BUILD_NUMBER})`,
    "tunnel-identifier": process.env.TRAVIS_JOB_NUMBER
},
...
];

exports.config = new ProtractorConfigBuilder()
    .withSauceUsername(process.env.SAUCE_USERNAME)		// (1)
    .withSauceAccessKey(process.env.SAUCE_ACCESS_KEY)	// (2)
    .withMultiCapabilities(capabilities)				// (3)
    .withMaxSessions(5)									// (4)
    .build();
```

Now the `gulpfile` has to be updated the same way it was done for Karma. Use the CI configuration file on Travis.

``` js
import gulp from "gulp";
import gutil from "gulp-util";
import protractorLib from "gulp-protractor";

const protractor = protractorLib.protractor;

let protractorConfigFile = () => {
    if(gutil.env.CI) {
        return `${paths.testE2E}config/protractor.ci.config.js`;
    }
    return `${paths.testE2E}config/protractor.local.config.js`;
};

gulp.task("test:e2e:protractor", () => {
    return gulp
        .src(`${paths.testE2E}config/protractor.bootstrap.js`)
        .pipe(protractor({
            configFile: protractorConfigFile()
        }))
        .on("error", err => {
            throw err;
        });
});
```

At last make sure to adapt the Travis file to include the Sauce Labs user name as environment variable and the access key as secure environment variable. Also enable the Sauce Connect addon. This addon will use the user name and access key to set up a secure [tunnel](http://dev.topheman.com/setup-travis-ci-saucelabs-for-protractor/) between Travis and Sauce Labs. Protractor isn't able to do this itself like `karma-sauce-launcher`. Make sure both Protractor and Karma are now using the tunnel set up by Travis.
	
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
