Code analysis services can point out potential issues by performing static code analysis. Every time a change is pushed to version control all code will be checked for known bad practices and potential problems. This way code analysis services can make you aware of parts of your code that need some extra attention. 

For front-end projects most of these services check the code using a couple of linting tools with a certain set of preconfigured rules. So most of these services aren't that interesting for front-end projects. It is better to integrate a linting and style checking tool in your build and check all configured rules every time the build is triggered. This way it even isn't possible to push 'bad' code.

An interesting service however is [bitHound](https://www.bithound.io). It isn't just checking a set of linting rules configured in the service itself, it is using the rules configured in your projects build. Besides that it is also doing some extra useful checks and even analyzing the dependencies you use.

## [bitHound](https://www.bithound.io)
bitHound is by far my favorite code analysis service. It is at the moment still in beta but it is already a great tool. Node and front-end projects written in JavaScript, TypeScript or JSX making use of npm and/or bower are the main target. One of the things that makes bitHound stand out is that it uses the linting and style checking configuration retrieved from your project repository. Besides those rules it also checks for duplication, file length and method complexity. And that's not all, bitHound also analyzes all the npm and bower project dependencies. Not only is checked whether your dependencies are outdated but also whether you've got unused or deprecated dependencies or even dependencies with security risks.

## [Codacy](https://www.codacy.com/)
Codacy is the runner-up. It supports more languages than bitHound: JavaScript, Scala, Ruby, Java, Python and PHP. It also supports a lot of linting tools, e.g. ESLint, CSSLint, SCSSLint, [...](https://www.codacy.com/patterns), but the rules are managed in Codacy instead of using the rules configured in the project repository. Check out the [AngularJS](https://www.codacy.com/app/opensource/angular-js/dashboard) project as example. The UI is nice and the issues section is quite clear.

## [Code Climate](https://codeclimate.com/)
Code Climate supports even more languages: JavaScript, Ruby, PHP, Python, CSS, CoffeeScript and Go. It almost uses the same set of linters as Codacy: ESLint, CSSLint, SCSSLint, [...](https://codeclimate.com/engines), but it has the same disadvantage that the rules are managed in the service itself. An example of [AngularJS](https://codeclimate.com/github/angular/angular.js) shows that the UI is a bit busy in comparison with Codacy and that the issues aren't always very clear.

## [Scrutinizer](https://scrutinizer-ci.com/)
At last there is Scrutinizer. It supports Ruby, PHP, Python and it is not just a code analysis tool. It also is a continuous integration server and manages deployment of the monitored application. It has a very nice UI and looks rather promising.
