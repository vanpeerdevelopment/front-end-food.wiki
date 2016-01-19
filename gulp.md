[Gulp](http://gulpjs.com/), [Grunt](http://gruntjs.com/), [Brocolli](http://broccolijs.com/), [Mimosa](http://mimosa.io/), [Jake](http://jakejs.com/), [Brunch](http://brunch.io/) are just some of the task runners out there which you could use to automate your front-end workflow. Choosing between them isn't really easy and often just a matter of taste. The two most popular task runners with the biggest community at the moment are gulp and grunt. 

## Gulp vs. Grunt
There are [many](https://medium.com/@preslavrachev/gulp-vs-grunt-why-one-why-the-other-f5d3b398edc4#.d89f7xl7d), [many](http://jaysoo.ca/2014/01/27/gruntjs-vs-gulpjs/), [many](http://markdalgleish.github.io/presentation-build-wars-gulp-vs-grunt/#1) grunt vs. gulp blog posts. The recurring differences that are mentioned in the different posts are the following.

### Configuration vs. Code
Grunt values configuration over code. The major part of the [Gruntfile](http://gruntjs.com/sample-gruntfile) is configuration of plug-ins. This is the opposite of the gulpfile. Gulp values code over configuration, you don't just configure plug-ins, you write code which streams results from one function to the other to define the task at hand. 

### Built-in Tasks vs. Micro-tasks
Grunt has a bunch of built-in, commonly used tasks which you can configure and then use to compose your own tasks. Gulp has no built-in tasks, it just provides a way to combine micro-tasks into something you want to define as a task.

### Task Definition
In grunt a task is simply an array of several plug-in configurations which get executed independently and sequentially. The independent execution also has as effect that almost all plug-ins read their input from the file system and write their output to the file system.  It is not possible to pass the result from the one plug-in to the next one. This way of working requires quite a lot IO, which makes grunt a bit slower.  
In gulp on the other hand [tasks](https://github.com/gulpjs/gulp/blob/master/docs/API.md#gulptaskname-deps-fn) are defined by combining plug-ins and sending output of the one plug-in as input of the next using streams. No extra IO is needed. You can define task [dependencies](https://github.com/gulpjs/gulp/blob/master/docs/API.md#deps) by passing an array of dependent tasks as second argument of the `task` function. These tasks will be executed and completed before your task runs. Gulp uses [orchestrator](https://github.com/orchestrator/orchestrator) to run those dependencies asynchronously and in parallel. To make sure all dependent tasks are finished before the task itself is ran, orchestrator needs to be [notified when a dependent task finished](https://github.com/gulpjs/gulp/blob/master/docs/API.md#async-task-support). This an be done by accepting a callback and calling it when the task finishes, by returning a vinyl file stream or by returning a promise. Less IO and running tasks in parallel makes gulp faster than grunt.

## Npm as Task Runner
[Keith Cirkel](http://blog.keithcirkel.co.uk/) advocates to [stop using task runners such gulp and Grunt](http://blog.keithcirkel.co.uk/why-we-should-stop-using-grunt/). All task runners require you to install the task runner itself and plug-ins which are in fact just wrappers round other packages, e.g. `gulp-jshint` is a wrapper round `jshint`. So in the end you're always installing one more dependency than you really need: the task runner. Besides this you can only use packages with your task runner for which plug-ins exist. If a new linter is released you'll have to wait until a plug-in is created for it, to be able to use it in your task runner.  
Instead Keith prefers to use [npm as a task runner](http://blog.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool/) All tasks can be defined in the `scripts` object of npm's `package.json`. You can then simple run these scripts with th command `npm run task_name`. Another interesting post on this topic can be found [here](https://medium.com/@housecor/why-i-left-gulp-and-grunt-for-npm-scripts-3d6853dd22b8#.bi04ygq3v).

## [gulp](http://gulpjs.com/)
Since gulp seems to have quite some interesting advantages over grunt, I'm giving gulp a try. A list of available gulp plug-ins can be found [here](http://gulpjs.com/plugins/). The [API](https://github.com/gulpjs/gulp/blob/master/docs/API.md) exists of only 5 methods: `src`, `dest`, `task`, `watch` and `run`.

## [Installation](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md)
1. Install gulp globally since you want to run it on the command line  
`npm install -g gulp`
2. Add gulp to the dev dependencies of your project to use it in the gulpfile  
`npm install -D gulp`
3. Create a `gulpfile` in your project root  
`touch gulpfile.js`

## [ES2015 Gulpfile](https://markgoodyear.com/2015/06/using-es6-with-gulp/)
Since gulp version 3.9.0 it is possible to write the `gulpfile` using ES2015. Gulp will automatically transpile the `gulpfile` to ES5 using [Babel](https://babeljs.io/). If you want to make us of new built-ins such as `Set`, `Symbol`, ... make sure to check out [this blog post](http://jamesknelson.com/teaching-gulp-es6-with-babel-6/).

1. Make sure you've got at least gulp v3.9.0 installed globally and locally  
`gulp -v`
2. Install `babel-core` as a dev dependency  
`npm install -D babel-core`
3. Rename `gulpfile.js` to `gulpfile.babel.js`  
`mv gulpfile.js gulpfile.babel.js`
4. Use ES2015 in the `gulpfile`

[Babel v6](https://babeljs.io/blog/2015/10/29/6.0.0/) redefines the goal of Babel. Initially Babel was an ES2015 transpiler that was built out of a set of transformers which adapted your code. It was possible to write plug-ins to hook into this transformation process. Since v6 Babel wants to be a [platform](http://jamesknelson.com/the-six-things-you-need-to-know-about-babel-6/), not just a ES2015 transpiler. When you install babel it will not transpile your JavaScript code by default. All original transformers are rewritten as plug-ins and all plug-ins are opt-in. Some presets are defined which group similar plug-ins so it is easy to configure them in [.babelrc](https://babeljs.io/docs/usage/babelrc/), e.g. the es2015 preset. To configure Babel v6 for ES2015 transpiling do the following.

1. In `package.json` update the `babel-core` version  
`"babel-core": "~6.0.0"`
2. Install the es2015 plugin preset  
`npm install -D babel-preset-es2015`
3. Add the es2015 preset to `.babelrc` or in `package.json`  
  1. package.json: `"babel": { "presets": ["es2015"] }`  
  2. .babelrc: `{ "presets": ["es2015"] }`

## [gulp-util](https://www.npmjs.com/package/gulp-util)
`gulp-util` groups a set of useful helper functions. One of them is `gulp-util.env` which can be used to parse command line arguments. The next example will uglify the JavaScript code if gulp is called with `production` as the `type` argument. This can be done as follows `gulp --type=production`. `gulp-util.env` can only be used to parse command line arguments. It [can not](https://github.com/gulpjs/gulp-util/issues/37) be used to retrieve environment variables. This should be done with `process.env`.

``` js
import gulp from "gulp";
import gutil from "gulp-util";
import uglify from "gulp-uglify";

gulp.task("build:app:src:js", () => {
	return gulp
		.src("'src/**/*.js")
		.pipe(gutil.env.type === "production" ? uglify() : gutil.noop())
		.pipe(gulp.dest("dist/"));
	}
});
```

## [del](https://www.npmjs.com/package/del) and [run-sequence](https://www.npmjs.com/package/run-sequence)
Before starting the gulp build task it is a good idea to first clean the `dist` output directory. This can be done using the [`del` plug-in](https://www.npmjs.com/package/del). The `del` function support the use of `globs` and returns a promise which it will resolve upon completion.

``` js
import gulp from "gulp";
import del from "del";

gulp.task("clean", () => {
	return del("dist/");
});
```

Cleaning the `dist` folder before running the build task is not possible the way shown below, because all dependent tasks will run in parallel.

``` js
import gulp from "gulp";

gulp.task("clean", ...);
gulp.task("build", ...);

gulp.task("default", ["clean", "build"]);
```

What is needed here is a way of running the tasks sequentially. We could try to define the `clean` task as a dependency and then start the `build` task, but there is no good way to start another task within a task function.

``` js
import gulp from "gulp";

gulp.task("clean", ...);
gulp.task("build", ...);

gulp.task("default", ["clean"], () => {
	// start build task
});
```

[Gulp 4](https://github.com/gulpjs/gulp/blob/4.0/CHANGELOG.md) will get rid of the dependencies in the task definition and support the separate definition of composing serial and parallel tasks. But [until then](https://github.com/gulpjs/gulp/issues/426#issuecomment-41208360) we can use the [`run-sequence` plug-in](https://www.npmjs.com/package/run-sequence).

``` js
import gulp from "gulp";
import del from "del";
import runSequence from "run-sequence";

gulp.task("clean", () => {
	return del("dist/");
});

gulp.task("build", [...]);

gulp.task("default", (callback) => {
	runSequence("clean", "build", callback);
});
```

## [gulp-plumber](https://www.npmjs.com/package/gulp-plumber)
When during the execution of a gulp tasks something goes wrong and results in an error, the entire task will be stopped. The task will stop accepting any new data. This is particularly annoying when you are developing and have set up some watches to reload your changes in a browser. When saving a file in the middle of an edit it is most likely you have introduced some compilation problems. If then a watch is triggered, e.g. transpiling JavaScript, the task will error and stop accepting any more data. To avoid this make use of the [`plumber`](https://gist.github.com/floatdrop/8269868) plug-in. Pipe all data from `gulp.src` immediately through plumber.

``` js
import gulp from "gulp";
import plumber from "gulp-plumber";

gulp
	.src("src")
	.pipe(plumber())
	.pipe(...)
	.pipe(gulp.dest("dest");
```

By adding `plumber` to a task it is possible the task doesn't stop with an error anymore when a fault occurs. E.g. when transpiling a test file with a compilation problem, the test file will be skipped and these tests will not run. Make sure to cover such cases by having lint setup on all JavaScript files and by having a good set of unit and end-to-end tests. When using `plumber` always think twice what will happen in case of errors and whether there is a different test or task that will cover a potential error that is 'eaten' by `plumber`.

## [gulp-babel](https://www.npmjs.com/package/gulp-babel)
`gulp-babel` allows you to write ES2015 code while browsers don't even fully support it yet. Babel will transpile your code to ES5 so browser understand your ES2015 scripts. To be able to transpile using gulp and Babel make sure you've got [`gulp-babel`](https://www.npmjs.com/package/gulp-babel) and [`babel-preset-es2015`](https://www.npmjs.com/package/babel-preset-es2015) installed as a project dependency using npm. In your `gulpfile` you can pipe all your JavaScript code through Babel, which is configured with the `es2015` preset. This will automatically enable all ES2015 babel plug-ins. 

``` js
import gulp from "'"gulp"'";
import babel from "'"gulp-babel"'";

gulp.task("'"build:app:js"'", () => {
	return gulp
		.src(["'"src/app/**/*.js"'"])
		.pipe(babel({
			presets: ["'"es2015"'"]
		}))
		.pipe(gulp.dest("'"dist/"'"));
});
```

If you want to transpile modules using the [`System.register` strategy](https://github.com/vanpeerdevelopment/front-end-food/wiki/JavaScript#systemregister) instead of the default [CommonJS strategy](https://github.com/vanpeerdevelopment/front-end-food/wiki/JavaScript#commonjs), install the dependency [`babel-plugin-transform-es2015-modules-systemjs`](http://babeljs.io/docs/plugins/transform-es2015-modules-systemjs/). Configure Babel to use this plug-in and also enable moduleIds, this way every module gets a name based on its file path.

``` js
import gulp from "'"gulp"'";
import babel from "'"gulp-babel"'";

gulp.task("build:app:js", () => {
	return gulp
		.src(["src/app/**/*.js"])
		.pipe(babel({
			moduleIds: true,
			presets: ["es2015"],
			plugins: ["transform-es2015-modules-systemjs"]
		}))
		.pipe(gulp.dest("dist/"));
});
```

## [gulp-concat](https://www.npmjs.com/package/gulp-concat)
`gulp-concat` can be used to concatenate a stream of files into a single file. By default it will concatenate files using the system newline symbol and put the resulting file in the base directory of the first file it processes

```js
import gulp from "gulp";
import concat from "gulp-concat";

gulp.task("build:app:js", () => {
	return gulp
		.src(["src/app/**/*.js"])
		.pipe(concat("app.js"))
		.pipe(gulp.dest("dist/"));
});
```

It is possible to define a path relative to the output destination by using the `path` option. The following snippet would put the concatenated file in `dist/app/app.js`.

```js
import gulp from "gulp";
import concat from "gulp-concat";

gulp.task("build:app:js", () => {
	return gulp
		.src(["src/app/**/*.js"])
		.pipe(concat({
				path: "app/app.js"
			}))
		.pipe(gulp.dest("dist/"));
});
```

## [gulp-ng-annotate](https://www.npmjs.com/package/gulp-ng-annotate/)
`gulp-ng-annotate` will annotate all dependency inject Angular functions. It support ES5 as input, so make sure to use it after transpiling your code. It is also best to apply it on your concatenated scripts to avoid breaking the source maps.

```js
import gulp from "gulp";
import babel from "gulp-babel";
import concat from "gulp-concat";
import ngAnnotate from "gulp-ng-annotate";

gulp.task("build:app:js", () => {
	return gulp
		.src(["src/app/**/*.js"])
		.pipe(babel())
		.pipe(concat("app.js"))
		.pipe(ngAnnotate())
		.pipe(gulp.dest("dist/"));
});
```

## [gulp-uglify](https://www.npmjs.com/package/gulp-uglify)
Uglification and minification reduces the size of the files which need to be send to the browser. This can drasictally speed up load times. The size can be reduced by removing new lines, shortening parameter names, removing comments, ... [`gulp-uglify`](https://github.com/terinjokes/gulp-uglify) is based on [`UglifyJS2`](https://github.com/mishoo/UglifyJS2). Simply pipe your files through the uglify plug-in to make it work.

```js
import gulp from "gulp";
import uglify from "gulp-uglify";

gulp.task("build:app:js", () => {
	return gulp
		.src(["src/app/**/*.js"])
		.pipe(uglify())
		.pipe(gulp.dest("dist/"));
});
```

## [gulp-cssnano](https://www.npmjs.com/package/gulp-cssnano)
While the `gulp-uglify` reduces the size of JavaScript files, `gulp-cssnano` reduces the size of css files in the same way.

```js
import gulp from "gulp";
import cssnano from "gulp-cssnano";

gulp.task("build:app:css", () => {
	return gulp
		.src(["src/app/**/*.css"])
		.pipe(cssnano())
		.pipe(gulp.dest("dist/"));
});
```

## [gulp-rename](https://www.npmjs.com/package/gulp-rename)
`gulp-rename` provides three different ways to change a filename. You can provide it a string which will be the new filename. It also accepts a function with as parameter path object. On this object you can change `dirname`, `basename` and `extname`. The last option is to pass an object on which you can set `dirname`, `basename`, `prefix`, `suffix` and `extname`.

``` js
import gulp from "gulp";
import concat from "gulp-concat";
import uglify from "gulp-uglify";
import rename from "gulp-rename";

gulp.task("build:app:js", () => {
	return gulp
		.src(["src/app/**/*.js"])
		.pipe(concat("app.js"))
		.pipe(uglify())
		.pipe(rename({
			suffix: ".min"
		}))
		.pipe(gulp.dest("dist/"));
});
```

## [gulp-ext-replace](https://www.npmjs.com/package/gulp-ext-replace)
`gulp-rename` lacks functionality to rename composite file extensions such as `.src.js`. With `gulp-ext-replace` it is possible to specify which extension you want to replace. E.g. when passing in a file with name `system.src.js`, `gulp-ext-replace` will transform it into `system.js`. `gulp-rename` will then transform it into `system.src.min.js`. .

``` js
import gulp from "gulp";
import mainBowerFiles from "main-bower-files";
import uglify from "gulp-uglify";
import rename from "gulp-rename";
import extReplace from "gulp-ext-replace";

gulp.task("build:vendor:js:bower", () => {
	return gulp
		.src(mainBowerFiles(...)
		.pipe(extReplace(".js", ".src.js"))
		.pipe(uglify())
		.pipe(rename({
			suffix: ".min"
		}))
		.pipe(gulp.dest("dist/vendor/"));
});
```

## [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps)
[Source maps](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/) make it possible to use the original non-minified/non-uglified, non concatenated source files for debugging without a performance impact on your application. Source maps can not only be generated for JavaScript, but also for css, ... By generating source maps your generated code will contain a reference to its source map, e.g. in the form of a comment. The source map will contain a mapping between the generated file and the original file. This way it is possible to debug in the original files while the generated files are being executed. In chrome the source maps can be found in the `sources` tab in the `source` folder.

To generate source maps using `gulp-sourcemaps` pipe the files through `sourceMaps.init()` before doing transformations on the files. Then pipe the files through some plug-ins doing transformations such as uglification, transpiling, ... These plug-ins must have [`gulp-sourcemaps` support](https://github.com/floridoo/gulp-sourcemaps/wiki/Plugins-with-gulp-sourcemaps-support). After doing all transformations write the source maps to a location relative to the destination.

```js
import gulp from "gulp";
import sourceMaps from "gulp-sourcemaps";
import babel from "gulp-babel";
import concat from "gulp-concat";
import ngAnnotate from "gulp-ng-annotate";
import uglify from "gulp-uglify";
import rename from "gulp-rename";

gulp.task("build:app:js", () => {
	return gulp
		.src(["src/app/**/*.js"])
		.pipe(sourceMaps.init())
		.pipe(babel())
		.pipe(concat("app.js"))
		.pipe(ngAnnotate())
		.pipe(uglify())
		.pipe(rename({
			suffix: ".min"
		}))
		.pipe(sourceMaps.write("./"))
		.pipe(gulp.dest("dist/app/"));
});
```

`gulp-uglify` supports the creation of source maps but seems to be the cause of [problems](https://github.com/terinjokes/gulp-uglify/issues/105) when combined with other source map compatible plug-ins. `gulp-uglify` doesn't seem to load the source maps already created by previous plug-ins. It just uses the streams it receives as original files. In order make it work first concatenate all files into a single file using `gulp-concat`. Somehow this fixes the `gulp-gulify` problem. Don't use the `path` option for the `gulp-concat` plug-in to put the output file in a specific folder relative to the destination. Just change the destination itself. When using the `path` option, only one source map for all the concatenated code seems to be created.

Add `gulp-ng-annotate` after concatenating all files. If you don't do this you'll get the following warning and the source maps won't work.

```
gulp-ng-annotate workaround for GH-26: change sourcemap `file` option from 
core.config.js` to `core/core.config.js`; if it breaks your sourcemap setup 
please comment at https://github.com/Kagami/gulp-ng-annotate/issues/26 
(you can mute this warning with `gulpWarnings: false` option)
```

## [karma](https://www.npmjs.com/package/karma)
Running test as part of your build is crucial to avoid regression. Karma is a test runner which can run all your tests and report whether all tests succeeded. It is possible to [use Karma directly](https://github.com/karma-runner/gulp-karma) using its API without an additional gulp plug-in.

When running tests as part of the build, Karma can only be started when the app is entirely built. There are two reasons for this. The first reason is that the Karma tests themselves are written in ES2015 and first need to be transpiled by the gulp build before they can be executed. Karma will run the tests in the `dist` folder which are transpiled by gulp-babel. The second reason is that it is best to run the tests against the exact same code used in production. So the source code that is loaded to run the Karma tests against is the transpiled, minified, concatenated source code available in the `dist` folder.

To run the tests a new Karma test server instance is created. An options object is passed telling Karma the location of the `karma.conf.js` file and to run all tests a single time. Next the server is started to run all tests configured in `karma.conf.js`. `__dirname` is a [node global](https://nodejs.org/docs/latest/api/globals.html) returning the directory of the script that currently is being executed. In this case the gulp build is being executed and thus the project root is returned.

``` js
/* global __dirname */

import gulp from "gulp";
import runSequence from "run-sequence";
import karma from "karma";

gulp.task("build", callback => {
	runSequence(
		...
		["build:app", "build:vendor", ...],
		"test:unit",
		...
		callback);
});
gulp.task("build:app", ["build:app:src", "build:app:test"]);

gulp.task("test:unit", callback => {
	new karma.Server(
		{
			configFile: `${__dirname}/test/unit/karma.conf.js`,
			singleRun: true
		},
		callback)
	.start();
});
```

During development it is also very handy to have the tests running continuously in the background. Before starting the Karma test server the source and test files have to be built by gulp and the necessary watches have to be set up. If the test server would start earlier it is possible the source and test files aren't available yet and the initial tests could fail. Whenever a source or test file is changed the gulp watches will reprocess the source and test files and update them in the `dist` folder. The changes in the `dist` folder will trigger Karma to run all tests again.

``` js
/* global __dirname */

import gulp from "gulp";
import runSequence from "run-sequence";
import karma from "karma";

gulp.task("dev", callback => {
	runSequence(
		"build",
		["watch:app", "watch:vendor", "watch:test:unit", "serve"],
		callback);
});
gulp.task("watch:app", ["watch:app:src", "watch:app:test"]);

gulp.task("watch:test:unit", callback => {
	new karma.Server(
		{
			configFile: `${__dirname}/test/unit/karma.conf.js`,
			singleRun: false
		},
		callback)
	.start();
});
```

## [gulp-protractor](https://www.npmjs.com/package/gulp-protractor)
The protractor end-to-end tests can only be started when the entire app is built because a web server running the application needs to be started to test against and because the test code which is written in ES2015 needs to be transpiled before it can be executed. 

Before starting the end-to-end tests a web server running the application is started. Next the protractor tests are executed and at last the webserver is stopped.

``` js
import gulp from "gulp";
import runSequence from "run-sequence";
import browserSync from "browser-sync";
import protractorLib from "gulp-protractor";

const protractor = protractorLib.protractor;

gulp.task("build", callback => {
	runSequence(
		...
		["build:app", "build:vendor", ...],
		"test:e2e",
		...
		callback);
});

gulp.task("test:e2e", callback => {
	runSequence(
		"test:e2e:server:start", 
		"test:e2e:protractor", 
		"test:e2e:server:stop", 
		callback);
});

gulp.task("test:e2e:server:start", callback => {
	browserSyncServer.init(
		{
			open: false,
			server: {
				baseDir: "dist/src"
			}
		},
		callback
	);
});

gulp.task("test:e2e:protractor", () => {
	return gulp
		.src("test/e2e/protractor.bootstrap.js")
		.pipe(protractor({
			configFile: "test/e2e/protractor.conf.js"
		}))
		.on("error", err => { throw err; });
});

gulp.task("test:e2e:server:stop", () => {
	browserSyncServer.exit();
});
```

## [gulp-protractor-qa](https://www.npmjs.com/package/gulp-protractor-qa)
`gulp-protractor-qa` is a great tool which gives you fast feedback about the locators used in your protractor tests. `protractor-qa` gets as input both the protractor test sources and the application html pages. It will check whether it can find a match for each locator used in the test sources in the application's html pages. If it can't find a match `protractor-qa` will give a warning. This is especially great during development. You'll get immediate feedback whether or not you're breaking some tests with your new changes. 

If the protractor tests are written in ES2015 make sure to tell protractor to watch the transpiled sources in `dist`, since it is not able to parse ES2015.

``` js
import gulp from "gulp";
import protractorQA from "gulp-protractor-qa";

gulp.task("protractor-qa", () => {
	 protractorQA.init({
		runOnce: true,
		testSrc: "dist/test/e2e/**/*.js",
		viewSrc: "src/app/**/*.html"
	});
});
```

## [gulp-eslint](https://www.npmjs.com/package/gulp-eslint)
`gulp-eslint` lets you lint your JavaScript code as part of your build. All JavaScript source code is piped through the `eslint` function. This way it will use the `.eslintrc` configuration file(s) of the project. Then the results are formatted using the default `eslint` formatter and sent to the `gulp` log. `eslint.failAfterError()` lets the build fail when a lint error occurred after linting all files. If you want faster feedback it is also possible to let the build fail after the first lint error with `eslint.failOnError()`.

``` js
import gulp from "gulp";
import eslint from "gulp-eslint";

gulp.task("lint", () => {
	return gulp.src("src/app/**/*.js")
		.pipe(eslint())
		.pipe(eslint.format())
		.pipe(eslint.failAfterError());
});
```

## [main-bower-files](https://www.npmjs.com/package/main-bower-files)
The `main-bower-files` plug-in will read the `bower.json` file, go through the dependencies and collect all main assets defined for each package. By default it will [ignore `devDependencies`](https://www.npmjs.com/package/main-bower-files#includedev). Interesting options are [`checkExistence`](https://www.npmjs.com/package/main-bower-files#checkexistence), when set to true the plug-in will fail when a main file can not be found The [`filter`](https://www.npmjs.com/package/main-bower-files#filter) option allows you to filter e.g. based on file extension.

``` js
import gulp from "gulp";
import mainBowerFiles from "main-bower-files";
	
gulp.task("build:vendor:js:bower", () => {
	return gulp
		.src(mainBowerFiles({
			checkExistence: true,
			filter: "**/*.js"
		}))
		.pipe(gulp.dest("dist/vendor/"));
});
```

## [browser-sync](https://www.npmjs.com/package/browser-sync)
While developing it is very handy to have a local web server available where you can immediately see the changes you're making. [`gulp-connect`](https://www.npmjs.com/package/gulp-connect) and [`gulp-webserver`](https://www.npmjs.com/package/gulp-webserver) are examples of gulp plug-ins which provide this functionality. After searching a bit more I came across a [gulp recipe](https://github.com/gulpjs/gulp/blob/master/docs/recipes/server-with-livereload-and-css-injection.md) making use of [BrowserSync](http://www.browsersync.io/). It's not just a regular web server that can serve and reload your static files. BrowserSync starts a server that is accessible by all devices on the network. When accessing the content on multiple devices it is even capable of syncing clicks, scrolls and user input. BrowserSync can also simulate slow networks. All it needs is a `<body>` element in your `index.html` because it will inject a script at the end of the `<body>` element to add all these cool features.

An overview of the API can be found [here](http://www.browsersync.io/docs/api/). The [`create`](http://www.browsersync.io/docs/api/#api-create) method lets you create a BrowserSync instance with a certain name, which can be started by calling [`init`](http://www.browsersync.io/docs/api/#api-init) with an options element. When invoking [`reload`](http://www.browsersync.io/docs/api/#api-reload) on the instance, depending on the argument, the entire instance or some content will be reloaded. [`stream`](http://www.browsersync.io/docs/api/#api-stream) can be used to inject new content such as css into the web page without reloading it. A list of all available options can be found [here](http://www.browsersync.io/docs/options/). The [`server`](http://www.browsersync.io/docs/options/#option-server) option can be used to indicate the root of the content. The [`files`](http://www.browsersync.io/docs/options/#option-files) option will set up a watches on all the listed files. If one of them changes the server will either inject the new content into the page (CSS and images) or will a full-page refresh. Manually reloading the server in watch tasks is not necessary anymore this way.

No separate [gulp](http://www.browsersync.io/docs/gulp/) plug-in exists for BrowserSync because you can simple use the API. The following example has a `dev` task which will `build` the application by moving all content from `src/app` to the `dist` folder. A watch will be added, if something in the `src/app` folder changes `build` will be executed again and when it is done the BrowserSync instance will reload itself because it watches all the files in the `dist` folder. `dev` will also start the `serve` task which will start the BrowserSync server in the `dist` folder.

``` js
import gulp from "gulp";
import browserSync from "browser-sync";

const browserSyncServer = browserSync.create("name");

gulp.task("dev", ["build", "watch", "serve"])

gulp.task("build", () => {
	return gulp
		.src("src/app/**/*")
		.pipe(gulp.dest("dist/"));
});

gulp.task("watch", () => {
	gulp.watch("src/app/**/*", ["build"]);
});

gulp.task("serve", () => {
	browserSyncServer.init({
		server: {
			baseDir: "dist/"
		},
		files: "dist/**/*"
	});
});
```

When running the gulp build it is possible you get a warning setting up some [watches failed](https://github.com/gulpjs/gulp/issues/217). This is due to a limit in the number of files a user can watch in linux. You can set this limit with following command.

``` bash
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
```

## [gulp-coveralls](https://www.npmjs.com/package/gulp-coveralls)
Reporting code coverage to a service like [coveralls](https://coveralls.io/) can help you identify parts of the code base which need some more testing attention. Using `gulp-coveralls` it is as easy as piping the `lcov.info` file, which is the result of running Karma with code coverage, to the coveralls plug-in.

To report code coverage after every successful build execute `gulp coverage` in the `after_success` step in `.travis.yml`. This will first run all unit tests using Karma with the [coverage configuration](https://github.com/vanpeerdevelopment/front-end-food/wiki/Code-Coverage). As a result the `lcov.info` file will be generated. This file can then be sent to Coveralls using the `gulp-coveralls` plug-in. No extra Travis configuration is needed to be able to send the report to Coveralls, because they both integrate out of the box. Under the hood `gulp-coveralls` uses [`coveralls`](https://www.npmjs.com/package/coveralls), which will make use of this Travis-Coveralls integration to publish the test coverage report to the correct repository.

``` js
import gulp from "gulp";
import runSequence from "run-sequence";
import karma from "karma";
import coveralls from "gulp-coveralls";

gulp.task("coverage", callback => {
	runSequence(
		"test:coverage",
		"coveralls",
		callback);
});

gulp.task("test:coverage", callback => {
	new karma.Server(
		{
			configFile: `${__dirname}/test/config/karma.coverage.config.js`,
			singleRun: true
		},
		callback)
	.start();
});

gulp.task("coveralls", () => {
	return gulp
		.src("dist/test/unit/coverage/report/lcov.info")
		.pipe(coveralls());
});
```

## [gulp-gh-pages](https://www.npmjs.com/package/gulp-gh-pages)
`gulp-gh-pages` is a gulp plug-in that makes it possible to publish your static web pages to [GitHub pages](https://pages.github.com/) just by running a simple gulp task.  

### Configuration
First [create](https://help.github.com/articles/creating-project-pages-manually/) an orphan `gh-pages` branch for your project. Next install `gulp-gh-pages` and save it in your dev dependencies `npm install -D gulp-gh-pages`. Then define a deploy task in the `gulpfile`.

``` js
import gulp from "gulp";
import ghPages from "gulp-gh-pages";

gulp.task("deploy", () => {
	return gulp
		.src("./dist/**/*")
		.pipe(ghPages());
});
```

This is all you need to configure to publish the `dist` folder to GitHub pages with `gulp deploy`. The `gulp-gh-pages` plugin will do the work for you.

### Travis Integration
To make it possible to push the web pages to GitHub pages after each successful build on Travis, you need to pass some sort of credentials to Travis to be able to push to the gh-pages branch. It is best to generate an access token to your account for this in your GitHub settings. Encrypt it using the travis gem and put it in the travis environment variables. After a successful build configure the user name and email of the GitHub account you created the access token for. Also configure a [file store credential helper](https://git-scm.com/docs/git-credential-store) where git can search for credentials when `gulp-gh-pages` pushes. Store the user name and access token in there. It is important to configure these settings globally. It is not possible to do this on a project level because `gulp-gh-pages` will checkout the `gh-pages` branch later. Last but not least start the deploy task.

``` yml
env:
	- secure: "travis_encrypt(DEPLOY_TOKEN=access_token)"
   
after_success:
	- git config --global user.name "user_name"
	- git config --global user.email "user_email"
	- git config --global credential.helper "store --file=${TRAVIS_BUILD_DIR}/.git-credentials"
	- echo "https://user_name:${DEPLOY_TOKEN}@github.com" > ${TRAVIS_BUILD_DIR}/.git-credentials
	- gulp deploy
```

### Links
* [About custom domains for GitHub Pages](https://help.github.com/articles/about-custom-domains-for-github-pages-sites/)
	- [Adding a CNAME file to your repo](https://help.github.com/articles/adding-a-cname-file-to-your-repository/)
	- [Tips for configuring a CNAME record](https://help.github.com/articles/tips-for-configuring-a-cname-record-with-your-dns-provider/)
	- [Tips for configuring an A record](https://help.github.com/articles/tips-for-configuring-an-a-record-with-your-dns-provider/)	
* [Custom 404](https://help.github.com/articles/custom-404-pages/)

## Shortcuts
* `gulp -T`, `gulp --tasks`  
Show the task dependency tree
* `gulp --tasks-simple`  
Show a list of available tasks

## Links
* [Getting started with gulp (Mark Goodyear)](https://markgoodyear.com/2014/01/getting-started-with-gulp/)
* [Building with gulp (Callum Macrae)](http://www.smashingmagazine.com/2014/06/building-with-gulp/)
* [Glob syntax](https://github.com/isaacs/node-glob)
* [Browsersync](http://www.browsersync.io/docs/gulp/)
* [cheatsheet](https://github.com/osscafe/gulp-cheatsheet)
* [gulp-changed](https://github.com/sindresorhus/gulp-changed)
* [gulp-cached](https://github.com/contra/gulp-cached)
* [gulp-remember](https://github.com/ahaurw01/gulp-remember)
* [gulp-newer](https://github.com/tschaub/gulp-newer)
