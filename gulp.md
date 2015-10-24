[Gulp](http://gulpjs.com/), [Grunt](http://gruntjs.com/), [Brocolli](http://broccolijs.com/), [Mimosa](http://mimosa.io/), [Jake](http://jakejs.com/), [Brunch](http://brunch.io/) are just some of the task runners out there which you could use to automate your front-end workflow. Choosing between them isn't really easy and often just a matter of taste. The two most popular task runners with the biggest community are gulp and grunt. 

## Gulp vs. Grunt


## Npm as Task Runner
[Keith Cirkel](http://blog.keithcirkel.co.uk/) advocates to [stop using task runners such gulp and Grunt](http://blog.keithcirkel.co.uk/why-we-should-stop-using-grunt/). All task runners require you to install the task runner itself and plug-ins which are in fact just wrappers round other packages, e.g. `gulp-jshint` is a wrapper round `jshint`. So in the end you're always installing one more dependency than you really need: the task runner. Besides this you can only use packages with your task runner for which plug-ins exist. If a new linter is released you'll have to wait until a plug-in is created for it, to be able to use it in your task runner.
Instead Keith prefers to use [npm as a task runner](http://blog.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool/) All tasks can be defined in the `scripts` object of npm's `package.json`. You can then simple run these scripts with th command `npm run task_name`.
