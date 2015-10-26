[Travis CI](https://travis-ci.org/)

[Docs](http://docs.travis-ci.com/)

### [Getting Started](http://docs.travis-ci.com/user/getting-started/)
1. Sign in to Travis CI with your GitHub account and accept the GitHub access permissions configuration.
2. Go to your Travis CI profile page and enable Travis CI build for the repository of your liking. (only possible for public repo you have admin access to), do not enable 'build only if .travis.yml is present', if you enable it no build will run when an invalid or no .travis.yml is present. It might be confusing if no build is triggered if there is an invalid .travis.yml. It is better to nevertheless start the build and let it fail with a message the .travis.yml file is invalid.
3. Add a `.travis.yml` file to the root of your project
4. Push and first build will be started

### [Customizing the build](http://docs.travis-ci.com/user/customizing-the-build/)
1. The [build lifecycle](http://docs.travis-ci.com/user/customizing-the-build/#The-Build-Lifecycle) exists of two steps, with some additional pre and post hooks
  1. install: install any required dependencies
  2. script: run the build script

### [Node.js](http://docs.travis-ci.com/user/languages/javascript-with-nodejs/)

### [GUI and Headless Browser Tests](http://docs.travis-ci.com/user/gui-and-headless-browsers/)

### [Encrypting keys](http://docs.travis-ci.com/user/encryption-keys/)

### [Validate .travis.yml](http://lint.travis-ci.org/)

### [CodeClimate](http://docs.travis-ci.com/user/code-climate/) 

### [Build Notify Linux](https://bitbucket.org/Anay/buildnotify/wiki/Home)

### [Apps](http://docs.travis-ci.com/user/apps/)
