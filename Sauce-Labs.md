One of the hard things about developing web applications is that they will used in a very wide range of browsers, browser versions and platforms. It is very hard to continuously check compatibility. A good way to check whether the application is at least compatible with a certain set of browsers is by running all automated tests against this set of browsers. But installing all those browsers locally or on the continuous integration server isn't fun. And what about browsers for different platforms or even mobile devices? How to install those?

This is where services such as [Sauce Labs](http://saucelabs.com) and [BrowserStack](https://www.browserstack.com/) come into play. They provide a [wide range](https://saucelabs.com/platforms/) browsers and browser versions on several platforms and devices. By using these services and integrating with them it isn't necessary anymore to  install all those browsers yourself.

My favorite service is Sauce Labs because it is totally free for [open source](https://saucelabs.com/opensauce/) projects and since it has very good integration with [Travis](https://docs.travis-ci.com/user/sauce-connect/), [Karma](https://www.npmjs.com/package/karma-sauce-launcher) and Protractor. All you need to do to get yourself a free account is sign up with your GitHub account and give a short description of your open source project. In return you get unlimited testing minutes on 5 parallel vm's.


## [karma-sauce-launcher](https://www.npmjs.com/package/karma-sauce-launcher)
[Unit Test in real browsers](https://blog.codecentric.de/en/2014/11/testing-javascript-karma-and-saucelabs/)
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
  8. captureTimeout
6. Travis
  1. add accesKey as secure env variable and use in conf file
  2. use correct karma.conf file in gulpfile based on CI env var
