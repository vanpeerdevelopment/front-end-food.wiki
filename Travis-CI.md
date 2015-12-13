[Travis CI](https://travis-ci.org/) is an online continuous integration service which makes it possible to automatically build, test and deploy your code every time you push to GitHub. It is totally free for open source projects. All you have to do is adding a `.travis.yml` file to your GitHub repository containing the build configuration for the project. [Codeship](https://codeship.com/documentation/languages/nodejs/) provides a similar service.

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

## [Encrypting Variables](http://docs.travis-ci.com/user/encryption-keys/)
Sometimes it is necessary to put some sensitive private data in the `.travis.yml` file, e.g. passwords or tokens for your GitHub account to be able to push to the repository from a Travis build. You don't want to put these variables unencrypted in the `.travis.yml` file. Travis generates a private-public key pair for each repository. You can encrypt the sensitive data using the public key and Travis will be able to decrypt it using the private key. This can be done with the travis Ruby gem. First you need to install [Ruby](http://stackoverflow.com/questions/26595620/how-to-install-ruby-2-1-4-on-ubuntu-14-04).
	
	sudo apt-get update
	sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev
	
	cd
	git clone git://github.com/sstephenson/rbenv.git .rbenv
	echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
	echo 'eval "$(rbenv init -)"' >> ~/.bashrc
	exec $SHELL

	git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
	echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
	exec $SHELL

	rbenv install 2.2.0
	rbenv global 2.2.0
	ruby -v

1. Install the Travis gem  
`gem install travis`
2. Change directory to your project directory to use the correct public key  
`cd project`
3. Use the `ecntrypt` command  
`travis encrypt PASSWORD=secret`
4. Put the result in the `env` section of `.travis.yml`  
`env:`  
`    - secure: "..."`
5. The PASSWORD will be available as [environment variable](http://docs.travis-ci.com/user/environment-variables) in the Travis build  
`${PASSWORD}`

## [Node.js](http://docs.travis-ci.com/user/languages/javascript-with-nodejs/)
If you want to build a Node based project set `language: node_js`. Define the version of Node you want to run your build with `node_js: 5.0`. The latest patch release of this version will be used. 
The default command used in the install phase is `npm install`.
The default command to run the build is `npm test`, you can specify in you `package.json` test script what to do. If you want to use gulp to run the build install gulp `before_script: npm install -g gulp`

	language: node_js
	node_js: 5.0

	[install: npm install]	<- default install commands

	before_script: npm install -g gulp

	[script: npm test] 		<- default script command
	script: gulp build 		<- custom gulp script command

## GUI Testing
When testing an application you normally have a set of end-to-end tests which click through the application like a real user would do. To be able to run this kind of tests on Travis you need to set up a virtual display before running the build. The tool used for this job is [`xvfb`](https://docs.travis-ci.com/user/gui-and-headless-browsers/#Using-xvfb-to-Run-Tests-That-Require-a-GUI).

``` yaml
before_script:
    - export DISPLAY=:99.0
    - sh -e /etc/init.d/xvfb start
    - sleep 3 # give xvfb some time to start
```

When end-to-end testing a web application you need a browser. By default an old firefox version is installed on every Travis instance. It is possible to install a specific version using the [firefox addon](https://docs.travis-ci.com/user/firefox/). The addon will update firefox before any of the travis lifecycle steps are executed.

``` yaml
# install latest version
addons:
    firefox: latest

# install v39.0
addons:
    firefox: 39.0
```

## Apps
A [chrome add-on](https://chrome.google.com/webstore/detail/my-travis/ddlafmkcenhiahiikbgjemcbdengmjbg) is available to monitor your Travis CI build statuses. Once added you'll quickly be able to check the current status of your builds.

## Links
* [`.travis.yml` validation](http://lint.travis-ci.org/)
* [Documentation](http://docs.travis-ci.com/)
* [Setting up services and databases](http://docs.travis-ci.com/user/database-setup/)
* [Using docker in builds](http://docs.travis-ci.com/user/docker/)
* [Language guides](http://docs.travis-ci.com/user/language-specific/)
* [Deployment guides](http://docs.travis-ci.com/user/deployment/)
* [Environment variables](http://docs.travis-ci.com/user/environment-variables/)
* [Using Code Climate](http://docs.travis-ci.com/user/code-climate/)
* [Using Sauce Labs](http://docs.travis-ci.com/user/sauce-connect/)
* [Apps](http://docs.travis-ci.com/user/apps/)
* [Bickle: Travis CI status in terminal](https://github.com/jiripospisil/bickle#readme)
