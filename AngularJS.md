While HTML is good for declaratively describing static web pages, it fails in declaring dynamic web pages for web applications. [AngularJS](https://angularjs.org/) is a framework to build dynamic web applications which provides HTML extensions in the form of directives to enhance HTML.
A good way to get to know AngularJS is to read the [introduction](https://docs.angularjs.org/guide/introduction) and [conceptual overview](https://docs.angularjs.org/guide/concepts) in order to get a general idea of what AngularJS has to offer. By following the [tutorial](https://docs.angularjs.org/tutorial) those general ideas are converted into hands-on experience. To get a more detailed insight of all the different features and how AngularJS internally works head over to the [developer guide](https://docs.angularjs.org/guide).

## AngularJS in Short
1. When the DOM and `<script src="angular.js"></script>` are loaded, [AngularJS searches for the `ng-app="app"` directive](https://docs.angularjs.org/guide/bootstrap).
2. AngularJS then loads the `"app"` [module](https://docs.angularjs.org/guide/module). Loading of modules happens in two consecutive phases: `config` and `run`. Before the `config` phase of the `"app"` module is done, the `config` phase of the modules it depends on is done. The same is true for the `run` phase.
  1. `angular.module('app', []).config((injectables) => {...})`  
  In the `config` phase the angular app is totally configured. All [components](https://docs.angularjs.org/guide/providers) are registered with the [`injector`](https://docs.angularjs.org/guide/di). In the `config` phase only constants and providers can be injected. This is to avoid services are instantiated before they are fully configured. At the end of the `config` phase the `injector` is fully configured and ready for use.
    1. registration of `specialized objects`: [controllers](https://docs.angularjs.org/guide/controller) (constructor), [directives](https://docs.angularjs.org/guide/directive) (factory), [filters](https://docs.angularjs.org/guide/filter) (factory), [animations](https://docs.angularjs.org/guide/animations) (factory)
    2. registration of `services`: values, constants, [factories (factory), services (constructor)](https://docs.angularjs.org/guide/services), providers
  2. `angular.module('app', []).run((injectables) => {...})`  
  The `run` phase can be used to kick-start the application, e.g. registering some general event listeners. In he `run` phase services, values and constants can be injected. No providers can be injected to avoid further configuration of the system during runtime.
3. The [template](https://docs.angularjs.org/guide/templates) which contains the `ng-app` directive is [compiled](https://docs.angularjs.org/guide/compiler) using `$compile` service and `$rootScope`.
  1. `compile`  
  The `$compile` service will parse the template and register for each element which directives need to be applied. Next the directives are sorted by priority. Then each directives `compile` function is executed. The actual compilation of the directive only happens the first time the `compile` function is called. The result is a `link` function for each directive.
  2. `link`  
  The `$compile` service links the template with the scope creating the [two-way data-binding](https://docs.angularjs.org/guide/databinding) by execution the `link` functions. The `injector` will provide the necessary services, current scope or create controllers, filters, ... In this step listening directives such as `ng-click` will set up listeners on the element and observing directives such as `ng-model` or `{{model}}` set up `watches` on the scope. At this point the view is initialized.
4. When the user changes the values on the model or when values are changed within the controller, the view needs to be updated to represent these [model mutations](https://docs.angularjs.org/guide/scope).
  1. For mutation to be seen by AngularJS these mutations need to happen within the `$apply` function. If a mutation is done from outside angular-world it is important to call this function to notify AngularJS the model could have changed.
  2. At the of `$apply` a `digest cycle` is scheduled on `$rootScope`. All `watched` [expressions and functions](https://docs.angularjs.org/guide/expression) are checked for model mutations. If the model is mutated the `watch` listener is executed. It is possible his leads to another model mutation. The `digest cycle` continues until the model is stable.
  3. The browser re-renders the DOM.

## [AngularJS Style Guide (John Papa)](https://github.com/johnpapa/angular-styleguide)
John Papa's AngularJS style guide is a very good source with best practices and guidelines concerning AngularJS. It is supported by the AngularJS team. An example project following he principles in the style guide can be found [here](https://github.com/johnpapa/ng-demos/tree/master/modular). 

## Routing
Several AngularJS modules exist which can be used to implement routing in your AngularJS app:
* [`ngRoute`](https://docs.angularjs.org/api/ngRoute)  
`ngRoute` is an Angular module providing [basic routing](http://blog.thoughtram.io/angularjs/2015/02/19/futuristic-routing-in-angular.html#the-routing-we-know). In the `config` phase of your app the `$routeProvider` is configured. For each url a template and controller are defined which need to be loaded when navigating to the url. The `ng-view` directive is used in `index.html` to indicate where the template needs to be loaded. It is possible to have parameters in urls such as `person/:personId`, these are accessible in the controller using the `$routeParams` service. It is also possible to resolve dependencies before the controller is loaded in the `resolve` property,  e.g. fetching a person from the backend. These dependencies can then be injected in the controller.
*	[`ui.router`](https://github.com/angular-ui/ui-router)  
`ui.router` was created because of some shortcomings in `ngRoute` which made it not so easy to use and manage for larger applications. `ui.router` is a state-based router, not a url-based router like `ngRoute`. In the `config` phase of your app he `$stateProvider` is configured. For each [state](https://github.com/angular-ui/ui-router/wiki) the url, template url and controller are defined which need to be loaded when navigating to this state. The `ui-route` directive is used to indicate where to load templates. These templates can again contain the `ui-route` directive, which makes [nested views](https://github.com/angular-ui/ui-router/wiki/Nested-States-and-Nested-Views) possible. Templates will be inserted into the `ui-view` of its parent's state template. In a similar way multiple `ui-router` directives can also be used in the same template to create [sibling views](https://github.com/angular-ui/ui-router/wiki/Multiple-Named-Views). [Url parameters](https://github.com/angular-ui/ui-router/wiki/URL-Routing#url-parameters) and [resolving](https://github.com/angular-ui/ui-router/wiki#resolve) data can also be used. The parameters can be accessed using the `$stateParams`service. Using `ui-sref` directive it is possible to generate hrefs to states. 
*	[`ngNewRouter`](http://angular.github.io/router/)  
`ngNewRouter` is the new router for AngularJS 2 and is also available for AngularJS 1.x. It's AngularJS answer to the shortcomings in `ngRoute`. It offers much the same functionality as `ui-router` but is component-based instead of state-based. Applications are build with components, which can contain components, which can contain components, ... `ngNewRouter` can be configured at runtime. Just inject the `$router` service in a controller and configure which path matches which component using `$router.config`. The template name and controller name will be derived based on defaults, which can be overridden by configuring the [`$componentLoaderProvider`](http://angular.github.io/router/). The `ng-viewport` directive is used to indicate where template should go. Multiple `ui-viewports` can be added to support sibling views. When a component is loaded the controller will be constructed, injecting all necessary dependencies. `ngNewRouter` adds a couple activation an deacivation [lifecycle hooks](http://angular.github.io/router/lifecycle). Whenever a component is loaded a new child router is created which can be injected into the component's controller to add new routing configuration. This way it is also possible to create nested views. Using `ng-link` it is possible to generate hrefs to components, possibly including route parameters. These parameters can be accessed using the `$routeParams` service. Jurgen Van de Moere has written a very nice [blog post](http://www.jvandemo.com/a-10-minute-primer-to-the-new-angular-router/#child-routers) explaining the new router and how to set it up.

## [$location.html5Mode](https://docs.angularjs.org/guide/#hashbang-and-html5-modes)
It is possible to [get rid of the hashtag](https://scotch.io/quick-tips/pretty-urls-in-angularjs-removing-the-hashtag) in Angular's URLs by enabling `html5Mode`. In browsers which support the [HTML5 history API](https://html.spec.whatwg.org/multipage/browsers.html#the-history-interface), URLs without hashtags will be used. In other browser Angular will fall back on the hashbang strategy. Besides nicer URLs Angular will also rewrite the URLs instead of reloading the page to keep a nicer history. All relative links in your application can now be written without the hashtag. You can enable this by configuring the `$locationProvider` and by setting the base path the `<head>` of your main html.

``` js
app.config($locationProvider => $locationProvider.html5Mode(true));
```

``` html
<head>
    <base href="/" />
</head>
```

By enabling html5Mode it isn't possible anymore to refresh pages or to go directly to a certain url in the application. A `404` will be returned saying the page can not be found. To make this work some [server side rewrites](https://github.com/angular-ui/ui-router/wiki/Frequently-Asked-Questions#how-to-configure-your-server-to-work-with-html5mode) need to be done.

## Dependency Injection
Angular's `$injector` has three different ways to know which services to [inject](https://docs.angularjs.org/guide/di#dependency-annotation) into functions.

* Implicit using parameter names  
``` js
module.controller("Controller", (dependency) => {...});
```
* Inline array annotation  
``` js
module.controller("Controller", ["dependency", (dependency) => {...}]);
```
* `$inject` property annotation  
``` js
let Controller = (dependency) => {...};
Controller.$inject = ["dependency"];
module.controller("Controller", Controller);
```

The first method won't work when minifying or uglifying your code because the parameter names will be shortened and `$injector` will not recognize anymore what to inject. The other two option will keep working but have as disadvantage that you need to keep the dependency array in sync with the dependencies. 

This is where [`ng-annotate`](https://github.com/olov/ng-annotate) comes into play. It will automatically add dependency annotations using the `$inject` property annotation technique. `ng-annotate` supports ES5 input so it needs to run on the output from Babel. When using Babel it is also necessary to put `"ngInject";` as first line of all methods that need to be annotated. It is not possible to use a comment `/* @ngInject */` because Babel seems to do something with it that makes `ng-annotate` not recognize it anymore.

``` js
export default class RouteController {

    constructor($router) {
        "ngInject";
        $router.config([{
            path: "/",
            component: "home"
        }]);
    }
}
```

It is best to use [strict dependency injection](https://docs.angularjs.org/guide/di#using-strict-dependency-injection) when relying on `ng-annotate`. You can enable it by adding `ng-strict-di` next to `ng-app`.

``` html
<html ng-app="app" ng-strict-di> ... </html>
```

Angular will now fail with the following warning whenever implicit dependency annotation is being used. This way you have fast feedback when `ng-annotate` forgets to annotate a certain function.

```
Error: [$injector:strictdi] function(e) is not using explicit annotation and cannot be invoked in strict mode
```

## [Debug Data](https://docs.angularjs.org/guide/production#disabling-debug-data)
AngularJS creates some debug data by default in the `html` files, e.g. css classes such as `ng-binding`, `ng-scope`, ... Tools like protractor will however need this debug information, so it can't be disabled for running tests.It can be disabled as follows.

``` js
app.config($compileProvider => $compileProvider.debugInfoEnabled(false));
```

## [ngCloak](https://docs.angularjs.org/api/ng/directive/ngCloak)
When an Angular application is loading the HTML template can sometimes be seen in its uncompiled form for a short while. It will quickly disappear causing a short flicker effect. To avoid this the `ngCloak` directive can be used. It can be applied on any HTML element and it will hide this entire element until it is compiled. When the compiler is processing an element and it notices the `ngCloak` attribute it will remove `ngCloak` when the template is compiled. This way the HTML template will only be visible in its compiled form. Hiding the element is done with the following CSS which is embedded in the Angular JavaScript code.

``` css
[ng\:cloak], 
[ng-cloak], 
[data-ng-cloak], 
[x-ng-cloak], 
.ng-cloak, 
.x-ng-cloak {
  display: none !important;
}
```

Normally Angular is only loaded at the end of the `<body>` element to avoid delaying the rendering of the DOM. But when Angular is loaded this late the CSS rule will also be loaded too late to avoid the flickering. To solve this the Angular code has to be loaded in the `<head>` or the CSS code has to be added to the application CSS file and loaded in `<head>`.

## [ngCsp](https://docs.angularjs.org/api/ng/directive/ngCsp)
If you need to implement the [CSP rules](https://developer.mozilla.org/en-US/docs/Web/Security/CSP) make sure to add the `ng-csp` directive to your html's `body` tag. This will prevent Angular form using `eval` when parsing and will also stop injecting custom styles into the document. Make sure to manually add `angular-csp.css` to avoid stuff from breaking.

## AngularJS and ES2015
* [Modules, Inheritance in AngularJS 1.x (thoughtram)](http://blog.thoughtram.io/angularjs/es6/2015/01/23/exploring-angular-1.3-using-es6.html)
* [ES2015 Controllers, services and directives in AngularJS 1.x](http://www.sitepoint.com/writing-angularjs-apps-using-es6/)
* [AngularJS 1.x and ES2015 Modules](http://fdietz.github.io/2015/04/14/day-2-how-to-build-your-own-team-chat-in-five-days-es6-modules-angularjs-systemjs-and-jspm.html)

## Links
* [AngularJS](https://angularjs.org/)
* [AngularJS Blog](https://blog.angularjs.org/)
* [Developer Guide](https://docs.angularjs.org/guide/introduction)
* [Tutorial](https://docs.angularjs.org/tutorial)
* [API Docs](https://docs.angularjs.org/api)
* [Error Docs](https://docs.angularjs.org/error)
* [AngularJS YouTube](https://www.youtube.com/user/angularjs)
* [Course](http://campus.codeschool.com/courses/shaping-up-with-angular-js/intro)
* [Angular 2](https://angular.io)
* [Thoughtram](http://blog.thoughtram.io/)
