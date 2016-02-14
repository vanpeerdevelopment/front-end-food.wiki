[Bower](http://bower.io/) is created by Twitter and released in 2012 as part of [Twitter's open source effort](https://engineering.twitter.com/opensource). Bower is as a package manager for the web, it helps you manage all dependencies of your front-end web application. These dependencies are saved in the `bower.json` file. By default Bower will install these dependencies in the `./bower_components` folder when running `bower install`. How you use these dependencies is up to you. They can manually be added to `index.html` or some kind of [task runner can do something with them](http://bower.io/docs/tools/). A list of available packages can be found [here](http://bower.io/search/).

## Bower vs. npm
The big difference between Bower and npm is the way they handle transitive dependencies. Npm installs a dependency together with all its transitive dependencies. Each dependency can have its own version of a certain transitive dependency. Bower just installs the dependency, not the transitive dependencies. Installing transitive dependencies and choosing the one version to be used is up to the developer.
The way npm installs dependencies is great if space and latency is no issue, e.g. for developer tools such as gulp, grunt,... For the front-end this doesn't really work well, imagine loading 4 different versions of jQuery on a website. Bower is optimized for the front-end, requiring only one version for each package, reducing page load to a minimum.

## Installation
`npm install -g bower`

## [bower.json](https://github.com/bower/spec/blob/master/json.md)
A projects dependencies can be saved in a `bower.json` file. An initial `bower.json` file can be created using `bower init`. Besides `dependencies` and `devDevependencies` other interesting configurations are the following.

### [resolutions](https://github.com/bower/spec/blob/master/json.md#resolutions)
Dependency versions to automatically resolve with in case of conflicts

``` json
"resolutions": {
	"angular": "1.5.0"
}
```

### [overrides](https://roots.io/using-bootstrap-with-bower-how-to-override-bower-packages/)
When a package you install has no or an incorrect `main` configuration it is possible other tools depending on `bower-files` fail because they can't find the main entry point. It is possible to override the `main` of a package using `overrides` in your `bower.json`. 

``` json
"overrides": {
        "es6-module-loader": {
            "main": ["./dist/es6-module-loader.js"]
        }
    }
```

## [Configuration](http://bower.io/docs/config/)
Bower can be configured in different places. An overview of all possible configurations can be found [here](https://github.com/bower/spec/blob/master/config.md). By order of importance they are.

1. CLI arguments via `--config`, e.g. `--config.analytics=true`
2. environment variables, e.g. `bower_analytics=true`
3. `.bowerrc` in current directory
4. `.bowerrc` higher in the directory tree
5. `.bowerrc` in user's home folder
6. `.bowerrc` in global folder

## [Commands](http://bower.io/docs/api/)
* `bower init`  
Create a `bower.json` file
* `bower cache list`  
List cached packages
* `bower cache clean`  
Clean cached packages
* `bower install`  
Install all dependencies in `bower.json`
* `bower install -p`  
`bower install --production`    
Install all dependencies in `bower.json`, not dev dependencies
* `bower install <package>#<version>`  
Install a specified package
* `bower install <package>#<version> --save`  
`bower install <package>#<version> -S`   
Install specified package, add to `dependencies` in `bower.json`
* `bower install <package>#<version> --save-dev`  
`bower install <package>#<version> -D`   
Install package locally, add to `devDependencies` in `bower.json`
* `bower list`  
List local packages and possible updates
* `bower search <name>`   
Search a package by name
* `bower update <name>`  
Update package to newest version according to `bower.json`
* `bower install --config.interactive=false`  
Install all bower dependencies in [non-interactive mode](http://bower.io/docs/api/#non-interactive-mode). Running in non-interactive mode will disable commands such as init, register, login. It will also cause the install command to fail in case of resolution conflicts. This command will also be executed when the `CI` environment variable is set.
