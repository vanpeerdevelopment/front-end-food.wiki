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
