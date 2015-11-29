On this page I'll collect all interesting information concerning [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript). The 

## ECMAScript 5
ECMAScript 5 is the version of JavaScript that is currently supported in all 'modern' browsers.

### Books
* [JavaScript: The Good Parts, by Douglas Crockford](shop.oreilly.com/product/9780596517748.do)  
Once you know the basics of JavaScript this book gives a very nice overview of the good and bad parts of JavaScript. It indicates common mistakes and explains really well which subset of JavaScript to use to avoid making these mistakes.


## ECMAScript 2015 (ECMAScript 6)
ECMAScript 6 is the new version of JavaScript. It is currently not yet fully supported in modern browsers. An overview of the supported [features](http://es6-features.org) in the different browsers can be found [here](http://kangax.github.io/compat-table/es6/).  

### Books
* [Understanding ECMAScript 6, by Nicholas C. Zakas](https://leanpub.com/understandinges6)  
ECMAScript 6 is the new JavaScript version introducing interesting new functionalities such as classes and modules. The book gives a really nice overview of the new features in ECMAScript 6 and explains how these new features work. The book is not completely finished, but the most up to date version can be read for free [here](https://leanpub.com/understandinges6/read). It also has a [GitHub repository](https://github.com/nzakas/understandinges6) where the working copy can be found. ECMAScript 6

### Links
* [Luke Hoban ES6 Features](https://github.com/lukehoban/es6features)

## [Using ES2015 Today](http://www.mikeobrien.net/blog/developing-and-testing-es6-on-es5/)
Browsers [aren't ready yet](http://kangax.github.io/compat-table/es6/) to support ES2015, but tools such as Babel allow you to write ES2015 today. Babel will transpile the ES2015 code into ES5 code which browsers understand. 

### CommonJS
#### [gulp-babel](https://www.npmjs.com/package/gulp-babel)
Using the [gulp-babel](https://www.npmjs.com/package/gulp-babel) plug-in, you can transpile all your ES2015 to ES5 code as part of your gulp build. Babel will transform the new ES2015 features into ES5 code that simulates the new features. Pipe all your ES2015 JavaScript code through Babel configured to use the ES2015 preset as follows.

``` js
import gulp from 'gulp';
import babel from 'gulp-babel';

gulp.task('build:app:js', () => {
    return gulp
        .src(['src/app/**/*.js'])
        .pipe(babel({
            presets: ['es2015']
        }))
        .pipe(gulp.dest('dist/'));
})
```

#### [babel-polyfill](https://babeljs.io/docs/usage/polyfill/)
Babel can't support all ES2015 features by just transpiling them into ES5 code. It needs some extra support, in particular to simulate `Set`, `Map` and `Promise`. To be able to use these features the `babel-polyfill` needs to be added to your `index.html`. `babel-polyfill` can only be installed using `npm`, there is no [bower](https://babeljs.io/docs/usage/polyfill/) support yet.

``` cmd
npm install -S babel-polyfill
```

Now the polyfill can be found in `dist/polyfill.js` in the npm release. Instruct your gulp build to also process the polyfill in the `node_modules` folder and load it in your `index.html` before all Babel transpiled code is loaded.

``` html
<html>
<head>...</head>
<body>
    ...
    <!-- load polyfill -->
    <script type="text/javascript" src="vendor/babel-polyfill.js"></script>
    <!-- load app -->
    <script type="text/javascript" src="..."></script>
</body>
</html>
```

#### Module Loading
By using the Babel [ES2015 preset](http://babeljs.io/docs/plugins/preset-es2015/), ES2015 modules will transpiled to [CommonJS](http://babeljs.io/docs/plugins/transform-es2015-modules-commonjs/) modules. To be able to load these [CommonJS](http://requirejs.org/docs/commonjs.html) modules in the browser a module loader needs to be added to `index.html`. [SystemJS](https://github.com/systemjs/systemjs) supports loading ES6, AMD and CommonJS modules both in the browser and nodejs. It is build on top of the [ES6 Module Loader polyfill](https://github.com/ModuleLoader/es6-module-loader). Install both libraries using bower and add them to your `index.html` after the babel-polyfill and before the transpiled code. `es6-module-loader` is missing a `main` configuration so make sure to [override](https://github.com/vanpeerdevelopment/front-end-food/wiki/Bower#overrides) this.

``` cmd
bower install -S es6-module-loader
bower install -S system.js
```

``` html
<html>
<head>...</head>
<body>
    ...
    <!-- vendor -->
    <script type="text/javascript" src="vendor/babel-polyfill.js"></script>
    <script type="text/javascript" src="vendor/es6-module-loader.js"></script>
    <script type="text/javascript" src="vendor/system.js"></script>
    <!-- load app -->
    <script type="text/javascript" src="..."></script>
</body>
</html>
```

#### Load the Application
The final thing that needs to be done is loading the Babel transpiled code by loading a bootstrap script that will load your Angular application.

``` html
<html>
<head>...</head>
<body>
    ...
    <!-- vendor -->
    <script type="text/javascript" src="vendor/babel-polyfill.js"></script>
    <script type="text/javascript" src="vendor/es6-module-loader.js"></script>
    <script type="text/javascript" src="vendor/system.js"></script>
    <!-- load app -->
    <script type="text/javascript" src="app/app.bootstrap.js"></script>
</body>
</html>
```

First configure SystemJS with the base location of your JavaScript files, `baseURL`. This is necessary because CommonJS uses XHR request to fetch scripts it needs to load using `import` from the server. Then import the JavaScript file containing the definition of your main Angular module `app`. Make sure the entire application is wired together making use of ES2015 modules. This way all necessary JavaScript code is executed when loading your Angular `app` module. When the application is loaded a callback is added to [manually bootstrap angular](https://docs.angularjs.org/guide/bootstrap#manual-initialization) when the document is entirely loaded. It is not possible anymore to use `ng-app` to automatically load the application. Because CommonJS uses XHR request to fetch all the scripts it needs to load instead of just executing a script on the client side, Angular would bootstrap before the application modules are loaded.

``` js
/* app/app.bootstrap.js */

System.config({
    baseURL: "/app"
});

System
    .import("app.module.js")
    .then(() =>
        angular
        .element(document)
        .ready(() => angular.bootstrap(document, ["app"]))
    );

```

#### Disadvantages
When a module is imported using SystemJS and when the underlying module system is CommonJS an XHR request will be done to the server to fetch the module script. This has a couple drawbacks.
* Not [CSP](http://www.html5rocks.com/en/tutorials/security/content-security-policy/) compatible
* No automatic Angular bootstrap possible, Angular would load before the application is imported
* Not possible to concatenate all JavaScript files because CommonJS needs to be able to fetch them individually
* Not making use of [zebra striping](https://github.com/ModuleLoader/es6-module-loader/blob/master/docs/circular-references-bindings.md) for solving circular dependencies

### System.register
#### [gulp-babel](https://www.npmjs.com/package/gulp-babel)
To be able to use the `System.register` strategy `gulp-babel` needs to be configured to use the [`transform-es2015-modules-systemjs`](http://babeljs.io/docs/plugins/transform-es2015-modules-systemjs/) plug-in to transpile modules instead of the default [`transform-es2015-modules-commonjs`](http://babeljs.io/docs/plugins/transform-es2015-modules-commonjs/) plug-in. Make sure to install `babel-plugin-transform-es2015-modules-systemjs` using npm. Another very important difference is the [`moduleIds`](http://babeljs.io/docs/usage/options/) configuration. By setting it to true an explicit name will be given to modules based on the location of the file it was defined in. The name of the module will be equal to the name that gulp passes to babel minus the JavaSript extension. E.g. the module defined in `src/app/home/home.module.js` would get as name `home/home.module`. If the `moduleIds` configuration is set to false SystemJS will throw exceptions on registering the modules telling you that it isn't possible to register anonymous scripts. At last the scripts are also concatenated to make it easy to load them in `index.html`.

``` js
import gulp from 'gulp';
import babel from 'gulp-babel';
import concat from 'gulp-concat';

gulp.task("build:app:js", () => {
    return gulp
        .src(["src/app/**/*.js"])
        .pipe(babel({
            moduleIds: true,
            presets: ["es2015"],
            plugins: ["transform-es2015-modules-systemjs"]
        }))
        .pipe(concat("app.js"))
        .pipe(gulp.dest("dist/app/"));
});
```

#### [babel-polyfill](https://babeljs.io/docs/usage/polyfill/)
The `babel-polyfill` has to be loaded the same way as for CommonJS.

#### [Module Loading](https://github.com/ModuleLoader/es6-module-loader/blob/master/docs/production-workflows.md)
Both the `es6-module-loader` and `system.js` need to be loaded the same way as for CommonJS too. To be able to use `System.register` it is necessary to load the `system-register-only` script in `index.html`. This is part of `system.js` which was installed using bower. `system-register-only` is not part of the `main` configuration of `system.js`, [override](https://github.com/vanpeerdevelopment/front-end-food/wiki/Bower#overrides) this. Add the library to `index.html` after `babel-polyfill` but before loading the application.

``` html
<html>
<head>...</head>
<body>
    ...
    <!-- vendor -->
    <script type="text/javascript" src="vendor/babel-polyfill.js"></script>
    <script type="text/javascript" src="vendor/es6-module-loader.js"></script>
    <script type="text/javascript" src="vendor/system.js"></script>
    <script type="text/javascript" src="vendor/system-register-only.js"></script>
    <!-- load app -->
    <script type="text/javascript" src="..."></script>
</body>
</html>
```

#### Load the Application
The only thing that's left to be done is loading the application. First load the transpiled Babel code. The script will be executed and all modules will be registered using `System.register`. Then simply import the main `app.module` and automatic Angular bootstrapping and you're up and running. There is no need anymore to configure the SystemJS `baseURL` because `System.register` doesn't load the modules with XHR request, but just with an inline script. This makes it CSP compatible. Because of the same reason it is also not necessary anymore to manually bootstrap Angular and concatenating the JavaScript files is also possible.

``` html
<html ng-app="app">
<head>...</head>
<body>
    ...
    <!-- vendor -->
    <script type="text/javascript" src="vendor/babel-polyfill.js"></script>
    <script type="text/javascript" src="vendor/es6-module-loader.js"></script>
    <script type="text/javascript" src="vendor/system.js"></script>
    <script type="text/javascript" src="vendor/system-register-only.js"></script>
    <!-- load app -->
    <script type="text/javascript" src="app/app.js"></script>
    <script type="text/javascript">
        System.import("app.module");
    </script>
</body>
</html>
```

#### Advantages
When a module is imported using SystemJS and when the underlying module system is `System.register` all disadvantages of CommonJS are solved.
* The modules are loaded as an inline script, this makes it [CSP](http://www.html5rocks.com/en/tutorials/security/content-security-policy/) compatible.
* No manual Angular bootstrap needed anymore because the Angular configuration is loaded as a simple script without making XHR requests.
* All files can be concatenated because `System.register` does not need the file name to fetch it using XHR.
* [zebra striping](https://github.com/ModuleLoader/es6-module-loader/blob/master/docs/circular-references-bindings.md) is used for solving circular dependencies. This is not really important because circular dependencies are rather a bad practice in Angular code.
