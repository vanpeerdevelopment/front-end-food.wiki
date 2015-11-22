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

### [gulp-babel](https://www.npmjs.com/package/gulp-babel)
Using the [gulp-babel](https://www.npmjs.com/package/gulp-babel) plug-in, you can transpile all your ES2015 to ES5 code as part of your gulp build. Babel will transform the new ES2015 features into ES5 code that simulates the new features. For more information check out the [gulp wiki page](https://github.com/vanpeerdevelopment/front-end-food/wiki/gulp#gulp-babel).

### [babel-polyfill](https://babeljs.io/docs/usage/polyfill/)
Babel can't support all ES2015 features by just transpiling them into ES5 code. It needs some extra support, in particular to simulate `Set`, `Map` and `Promise`. To be able to use these features the `babel-polyfill` needs to be added to your `index.html`. `babel-polyfill` can only be installed using `npm`, there is no [bower](https://babeljs.io/docs/usage/polyfill/) support yet.

``` cmd
npm install -S babel-polyfill
```

Now the polyfill can be found in `dist/polyfill.js` in the npm release. Move it to the place where your gulp build will search for non-bower dependencies and load it in your `index.html` before all Babel transpiled code is loaded.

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

### Module Loading
By using the Babel [ES2015 preset](http://babeljs.io/docs/plugins/preset-es2015/), ES2015 modules will transpiled to [CommonJS](http://babeljs.io/docs/plugins/transform-es2015-modules-commonjs/) modules. To be able to load these [CommonJS](http://requirejs.org/docs/commonjs.html) modules in the browser a module loader needs to be added to `index.html`. [SystemJS](https://github.com/systemjs/systemjs) supports loading ES6, AMD and CommonJS modules both in the browser and nodejs. It is build on top of the [ES6 Module Loader polyfill](https://github.com/ModuleLoader/es6-module-loader). Install both libraries using bower and add them to `index.html` after the `babel-polyfill`.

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

 Install both libraries using bower and add them to your index.html after the babel-polyfill and before the transpiled code.

### Load the Application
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

First configure SystemJS with the base location of your JavaScript files, `baseURL`. Then import the JavaScript file containing the definition of your main Angular module `app`. Make sure the entire application is wired together making use of ES2015 modules. This way all necessary JavaScript code is executed when loading your Angular `app` module. When the application is loaded a callback is added to [manually bootstrap angular](https://docs.angularjs.org/guide/bootstrap#manual-initialization) when the document is entirely loaded. It is not possible anymore to use `ng-app` to automatically load the application because Angular would bootstrap before the application modules are loaded.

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
