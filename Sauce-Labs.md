[Unit Test in real browsers](https://blog.codecentric.de/en/2014/11/testing-javascript-karma-and-saucelabs/), alternative is BrowserStack

1. Register for an [open source account](https://saucelabs.com/opensauce/) 
	1. Unlimited testing minutes
	2. 5 parallel vms
2. Remember username and access key
3. Install [karma-sauce-launcher](https://www.npmjs.com/package/karma-sauce-launcher)
4. Copy current karma config
5. Configure karma ([example](https://github.com/angular/angular.js/blob/master/karma-shared.conf.js))
  1. Browsers:
  	1. Remove phantomjs
  	2. Add all browser names you want to test, will be references in customLaunchers
  2. Add [customLaunchers](https://saucelabs.com/platforms/) for all browser names you just added 
  	  1. base: SauceLabs
  	  2. browserName
  	  3. version
  	  4. platform
  	  5. deviceOrientation: portrait, landscape
  3. sauceLabs: config properties shared across all browsers
  	1. username: default process.env.SAUCE_USERNAME
  	2. accesKey: default process.env.SAUCE_ACCESS_KEY
  	3. [connectOpions](https://github.com/bermi/sauce-connect-launcher#advanced-usage): options to send to sauce connect
  	4. build: id of the build, set by CI
  	5. testName: name of the unit test group
  	6. tunnelIdentifier: id of sauce connect tunnel
  	7. tags: for filtering in sauce labs account
  4. reporters: add sauceLabs to report test results to saucelabs
  5. plugins
    1. remove karma-phantomjs-launcher
    2. add karma-sauce-launcher
  6. singleRun: true
  7. Concurrency: 5
6. Travis
  1. add accesKey as secure env variable and use in conf file
  2. use correct karma.conf file in gulpfile based on CI env var
