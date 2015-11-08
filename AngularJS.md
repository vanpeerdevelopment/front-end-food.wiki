While HTML is good for declaratively describing static web pages, it fails in declaring dynamic web pages for web applications. [AngularJS](https://angularjs.org/) is a framework to build dynamic web applications which provides HTML extensions in the form of directives to enhance HTML.
A good way to get to know AngularJS is to read the [introduction](https://docs.angularjs.org/guide/introduction) and [conceptual overview](https://docs.angularjs.org/guide/concepts) in order to get a general idea of what AngularJS has to offer. By following the [tutorial](https://docs.angularjs.org/tutorial) those general ideas are converted into hands-on experience. To get a more detailed insight of all the different features and how AngularJS internally works head over to the [developer guide](https://docs.angularjs.org/guide).

## AngularJS in Short

1. when DOM content loaded and angular script in html loaded -> searches ng-app="app" directive
2. Load the "app" module and all its dependencies
3. config phase: (only providers, providers can be used to configure a service, and constants can be injected, to avoid instantiating of services before they're fully configured) first all config of dependencies is done, then all constants are handled, then all other config of this module is done, all services (recipes (injector has to know how to create it): values, constants, services, factories, providers) registered with injector, controllers, directives, filters, animations -> at the end of config injector is fully configured and ready to be used, all values, constants are registered and all provider factory functions are registered.  
4. run phase: (services, values and constants can be injected, no providers can be injected to avoid system config during runtime) execute all run blocks, used to kickstart the application
5. Compile the template that contains ng-app attribute using $compile and $rootScope
6. compile phase: compiler will go over all the elements and save the corresponding directives to be applied on them, compiler then sorts the directives by priority, execute each directives compile function. The result of the compile function is the link function.
7. linking phase: the compiler executes the link function, the injector will provide the necessary services and current scope, in this step it links the template to the scope creating a live two-way binding. In this step listening directives (ng-click) will setup listeners on the element and observing directives (ng-model, {{}}) setup watches on the scope.
8. At this moment the view is initialized
9. Model mutations in Angular world take place within he apply function. They can for instance occur by user interaction with the UI.
10. At the end of each apply function a digest cycle is scheduled on the rootScope, all watched expression are checked for model mutations. If the model is mutated the watch function is executed. If this would lead to a new model mutation a new digest cycle is scheduled, until the model is stable.
11. The browser re-renders the DOM.

## Links
* [AngularJS](https://angularjs.org/)
* [AngularJS Blog](https://blog.angularjs.org/)
* [Developer Guide](https://docs.angularjs.org/guide/introduction)
* [Tutorial](https://docs.angularjs.org/tutorial)
* [API Docs](https://docs.angularjs.org/api)
* [Error Docs](https://docs.angularjs.org/error)
* [AngularJS YouTube](https://www.youtube.com/user/angularjs)
* [Course](http://campus.codeschool.com/courses/shaping-up-with-angular-js/intro)
