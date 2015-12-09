[npm](https://www.npmjs.com/) is the node package manager. On the one hand you can use it to define and download the packages on which your Node based JavaScript application is depending. In this respect it is similar to what [maven](https://maven.apache.org/) is for Java applications. On the other hand npm can be used to install Node based tools such as [Gulp](http://gulpjs.com/) which can be used to improve your front-end development workflow. In this respect it is similar to a package manager such as apt-get.

## Installation
### Install
Node.js comes together with npm, so the only thing required to do is updating npm with the following command `sudo npm install npm -g`. You can check the installed version using `npm -v`

### Configure Default Directory
To avoid [possible permission errors](https://docs.npmjs.com/getting-started/fixing-npm-permissions) when installing packages globally it is safest to change the default directory for global packages.
When a package is installed globally it is downloaded into the directory `{prefix}/lib/node_modules`. The binary or a link to the binary is added in the directory `{prefix}/bin`. If this directory is on your path the installed package can immediately used from the command line.
Execute `npm config get prefix` to get the current value of `{prefix}`. On my machine this was `/usr`. This directory is owned by root and that's why I had to use `sudo` to install packages globally. Let's change the default directory.

1. Create and set the default directory  
`cd`  
`mkdir .npm_global`  
`npm config set prefix=$HOME/.npm_global`  
2. `which npm` still returns `/usr/bin/npm` as the location of npm, this can be fixed by reinstalling npm in the new default directory and adding this directory to the path in the `.bashrc` file  
`npm install npm -g`  
`export PATH="$HOME/.npm_global/bin:$PATH"`

## Global vs. Local
Node packages can be installed globally and locally. When installing packages globally they will be installed in the folder that was configured in the previous paragraph. The packages installed in global mode can be used on the command line because they are automatically added to he path. Packages which are installed locally will be installed in the folder `node_modules` in your current project directory. They won't be accessible on the command line, but their binaries will be available in `node_modules/.bin`. If you want to use a package from the command line, install it globally. If you define a `require` on the package somewhere in your code, install it locally. 

## [package.json](https://docs.npmjs.com/files/package.json)
At the root level of your project a `package.json` file can be defined to keep track of all project dependencies. This way everyone working on the project can easily share and install the correct version of all dependencies. An initial `package.json` file can be created with `npm init`. Dependencies can manually be added:

    "dependencies": {
        "package": "version",
        "other_package": "version"
    }

Dependencies can also be added by installing them on the command line with the `--save` flag.

When `npm install` is executed in a project directory containing a `package.json` all latest versions satisfying the version rules will be installed in the `node_modules` directory. If a package was already installed locally before it will not be updated. This can lead to some differences between different environments. Cleaning the `node_modules` directory and running `npm install` might result in newer version of the dependencies.

More on defining which versions are allowed for your project in the `package.json` can be found [here](https://docs.npmjs.com/getting-started/semantic-versioning). [Best practice](https://scotch.io/tutorials/node-and-npm-version-numbering-guide-and-best-practices) currently is to define dependency version such as `~3.9.0`, `3.9.x`. This means that if there are patch versions you want them but if there are minor or major version updates you don't want them automatically because it might break the application. You can [configure](https://docs.npmjs.com/misc/config#save-prefix) this as default when installing as follows.

``` bash
npm config set save-prefix='~'
```

## [Configuration](https://docs.npmjs.com/misc/config)
Configuration parameters for npm can be defined on different places (listed highest priority first).

1. command line flags: `--foo bar`
2. environment variables: `npm_config_foo=bar`
3. [npmrc files](https://docs.npmjs.com/misc/config#npmrc-files)
  1. per-project `./.npmrc`
  2. per-user `~/.npmrc`
  3. global `{prefix}/etc/npmrc`
  4. built-in `{prefix}/lib/node_modules/npm/npmrc`
4. default configuration

## Peer Dependencies
Npm modules can have peer dependencies. Prior to version 3, peer dependencies would always be installed when missing and raise exceptions when incompatible versions would be installed. This changed since version 3. The developer is responsible to install the peer dependencies manually before installing the actual module. If you install a module with a peer dependency that is not installed you get following error message. 

```
UNMET PEER DEPENDENCY dependency@*
```

## Cache
When a version of a package is downloaded it will be cached in `~/.npm`. If the same version of the package is installed again the package will be retrieved from the cache. Over time the cache might get quite large, clearing it with `npm cache clean` occasionally might be useful.

## Commands

* `npm search {package}`: search a package

### Local
* `npm list`  
List locally installed packages
* `npm list --depth=0`  
List locally installed packages, without transitive dependencies
* `npm install {package}`  
Install package locally, latest version unless defined otherwise in package.json
* `npm install {package[@version]} --save`  
`npm install {package[@version]} -S`   
Install package locally, add to `dependencies` in `package.json`
* `npm install {package[@version]} --save-dev`  
`npm install {package[@version]} -D`   
Install package locally, add to `devDependencies` in `package.json`
* `npm uninstall {package}`  
Uninstall package locally
* `npm uninstall {package} --save`  
`npm uninstall {package} -S`  
Uninstall package locally, remove from `dependencies` in `package.json`
* `npm uninstall {package} --save-dev`  
`npm uninstall {package} -D`  
Uninstall package locally, remove from `devDependencies` in `package.json`
* `npm outdated`  
List local packages that can be updated
* `npm outdated {package}`  
List possible updates for local package
* `npm update` 
Update local packages to the latest version satisfying the version in `package.json` 
* `npm update {package}`  
Update a local package to the latest version satisfying the version in `package.json` 

### Global
* `npm list -g`  
List globally installed packages
* `npm list -g --depth=0`  
List golbally installed packages, without transitive dependencies
* `npm install -g {package[@version]}`  
Install/update package globally
* `npm uninstall -g {package}`  
Uninstall package globally
* `npm outdated -g`  
List global packages that can be updated
* `npm outdated -g {package}`  
List possible updates for global package

## Links
* [Docs](https://docs.npmjs.com/)
* [The npm blog](http://blog.npmjs.org)
* [Installation](http://www.sitepoint.com/beginners-guide-node-package-manager/)
