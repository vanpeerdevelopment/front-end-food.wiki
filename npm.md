[Npm](https://www.npmjs.com/) is the node package manager. On the one hand you can use it to define and download the packages on which your Node based JavaScript application is depending. In this respect it is similar to what [maven](https://maven.apache.org/) is for Java applications. On the other hand npm can be used to install Node based tools such as [Gulp](http://gulpjs.com/) which can be used to improve your front-end development workflow. In this respect it is similar to a package manager such as apt-get.

## Installation
### Install
Node.js comes together with npm, so the only thing required to do is updating npm with the following command `sudo npm install npm -g`. You can check the installed version using `npm -v`

### Configure default directory
To avoid [possible permission errors](https://docs.npmjs.com/getting-started/fixing-npm-permissions) when installing packages globally it is safest to change the default directory for global packages.
When a package is installed globally it is downloaded into the directory `{prefix}/lib/node_modules`. The binary or a link to the binary is added in the directory `{prefix}/bin`. If this directory is on your path the installed package can immediately used from the command line.
Execute `npm config get prefix` to get the current value of `{prefix}`. On my machine this was `/usr`. This directory is owned by root and that's why I had to use `sudo` to install packages globally. Let's change the default directory.

1. Create and set the default directory  
`cd`  
`mkdir .npm_global`  
`npm config set prefix=~/.npm_global`  
2. `which npm` still returns `/usr/bin/npm` as the location of npm, this can be fixed by reinstalling npm in the new default directory and adding this directory to the path in the .bashrc file  
`npm install npm -g`  
`export PATH="$HOME/.npm_global/bin:$PATH"`

## Sites
* [Docs](https://docs.npmjs.com/)
* [The npm blog](http://blog.npmjs.org)
* [Installation](http://www.sitepoint.com/beginners-guide-node-package-manager/)