Code analysis services can point out potential issues by performing static code analysis. Every time a change is pushed to version control all code will be checked for known bad practices and potential problems. This way code analysis services can make you aware of parts of your code that need some extra attention. 

For front-end projects most of these services check the code using a couple of linting tools with a certain set of preconfigured rules. So the services aren't that interesting for front-end projects. It is better to integrate a linting and style checking tool in your build and check all configured rules every time the build is triggered. This way it even isn't possible to push 'bad' code.

## [Code Climate](https://codeclimate.com/)
* Languages: JavaScript, Ruby, PHP, Python, CSS, CoffeeScript, Go
* Uses ESLint, CSSLint, SCSSLint, [...](https://codeclimate.com/engines)
* Code coverage report
* Issues not always very clear and UI a bit busy
* Example: [AngularJS](https://codeclimate.com/github/angular/angular.js)

## [Codacy](https://www.codacy.com/)
* Languages: JavaScript, Scala, Ruby, Java, Python, PHP
* Uses ESLint, CSSLint, SCSSLint, [...](https://www.codacy.com/patterns)
* Code coverage report
* Nice and clear issues and UI
* Example: [AngularJS](https://www.codacy.com/app/opensource/angular-js/dashboard)

## [Scrutinizer](https://scrutinizer-ci.com/)
* Languages: Ruby, PHP, Python
* Code analysis + CI + Deploy
* Very nice UI
