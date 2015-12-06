## [Coveralls](https://coveralls.io/)
https://medium.com/@gunnarlium/es6-code-coverage-with-babel-jspm-karma-jasmine-and-istanbul-2c1918c5bb23#.mkpnxxc6b

Current karma setup uses gulp transpiled code => coverage can not be calculated against real source code. 
=> transpile source code in karma with sourcemaps
=> plug-in [karma-coverage](https://www.npmjs.com/package/karma-coverage) reporter, uses [istanbul](https://github.com/gotwarlost/istanbul) under the hood
	* preprocessor to indicate which sources to cover
	* add coverage reporter
	* add [coveragereporter config](https://github.com/karma-runner/karma-coverage/blob/master/docs/configuration.md)

=> now code coverage is shown for the transpiled code.
=> use isparta, intented to be used with karma, karma-coverage to calculate code coverage for babel transpiled code.
	* register isparta in coverageReporter config as instrumenter for the source files

## [Codecov](https://codecov.io/)


## Links
* [Istanbul](https://github.com/gotwarlost/istanbul)
