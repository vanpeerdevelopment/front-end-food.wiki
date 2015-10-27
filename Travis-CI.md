[Travis CI](https://travis-ci.org/) is an online continuous integration service which makes it possible to automatically build, test and deploy your code every time you push to GitHub. It is totally free for open source projects. All you have to do is adding a `.travis.yml` file to your GitHub repository containing the build configuration for the project.

### [Getting Started](http://docs.travis-ci.com/user/getting-started/)
1. Sign in to Travis CI with your GitHub account and accept the GitHub access permissions.
2. Go to your Travis CI profile page and enable Travis CI build for the repository of your liking. It is only possible to enable builds for public projects you have admin access to. Don't enable the `build only if .travis.yml is present` option on the project settings page. Enabling it will not start a build when no valid `.travis.yml` file can be found. It is less confusing to just let Travis CI build every time you push to GitHub even when an invalid `.travis.yml` is present. The build will fail and Travis will tell you your `.travis.yml` is invalid. This is easier than trying to find out why no build was started.
3. Add a `.travis.yml` file to the root of your project.
4. Push to GitHub and the first build will be started.

### [Customizing the build](http://docs.travis-ci.com/user/customizing-the-build/)
### Lifecyle
A Travis build has a fixed lifecycle which has the following phases.
1. `before_install`: 
In this phase typically additional packages, such as Ubuntu packages are installed which are required by the build. In this phase you install services which are required to set up your general project environment. Some more information on what's possible can be found [here](http://docs.travis-ci.com/user/installing-dependencies/).
2. `install`: all build required dependencies are installed, e.g. using `npm install`
3. `before_script`: do stuff just before the build
4. `script`: the actual build commands, e.g. `gulp build`
5. `after_success`, `after_failure`: e.g. push to GitHub pages, or print extra logs on failure
6. `after_script`: do something after the build independent of the build result

### Build Result
* If `before_install`, `install` or `before_script` fails the build will stop immediately and be reported to have `errored`. 
* If `script` fails the build will continue but will be reported to have `failed`.  
If `script` succeeds the build will reported as `success`
* Subsequent phases don't affect the build result.

### Customization
It is possible to run multiple commands in the script phase. Both commands will be run even when one of them fails. If one of them fails the build will be reported as failed.

	script:
	    - unit test
	    - integration test

If you only want the second command to run when the first succeeded you can achieve this as follows.

	script: unit test && integration test

## [Node.js](http://docs.travis-ci.com/user/languages/javascript-with-nodejs/)
If you want to build a Node based project set `language: node_js`. Define the version of Node you want to run your build with `node_js: 4.2`. The latest patch release of this version will be used. 
The default command used in the install phase is `npm install`.
The default command to run the build is `npm test`, you can specify in you `package.json` test script what to do. If you want to use gulp to run the build install gulp `before_script: npm install -g gulp`

	language: node_js
	node_js: 4.2

	[install: npm install]	<- default install commands

	before_script: npm install -g gulp

	[script: npm test] 		<- default script command
	script: gulp build 		<- custom gulp script command

## Apps
A [chrome add-on](https://chrome.google.com/webstore/detail/my-travis/ddlafmkcenhiahiikbgjemcbdengmjbg) is available to monitor your Travis CI build statuses. Once added you'll quickly be able to check the current status of your builds.

## Links
* [`.travis.yml` validation](http://lint.travis-ci.org/)
* [Documentation](http://docs.travis-ci.com/)
* [Setting up services and databases](http://docs.travis-ci.com/user/database-setup/)
* [GUI and headless browser testing](http://docs.travis-ci.com/user/gui-and-headless-browsers/)
* [Using docker in builds](http://docs.travis-ci.com/user/docker/)
* [Language guides](http://docs.travis-ci.com/user/language-specific/)
* [Deployment guides](http://docs.travis-ci.com/user/deployment/)
* [Encrypting sensitive data](http://docs.travis-ci.com/user/encryption-keys/)
* [Environment variables](http://docs.travis-ci.com/user/environment-variables/)
* [Using Code Climate](http://docs.travis-ci.com/user/code-climate/)
* [Using Sauce Labs](http://docs.travis-ci.com/user/sauce-connect/)
* [Apps](http://docs.travis-ci.com/user/apps/)
* [Bickle: Travis CI status in terminal](https://github.com/jiripospisil/bickle#readme)
