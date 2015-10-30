[Node.js](https://nodejs.org/) is a JavaScript runtime which is based on [V8](https://developers.google.com/v8/), the JavaScript engine used in Google Chrome. It was intended to be a runtime for server side JavaScript applications. But people saw more possibilities and started writing tools that run on Node.js to support them during development. A whole bunch of front-end development tools based on Node.js are available to support the front-end development workflow: [Gulp](http://gulpjs.com/), [Grunt](http://gruntjs.com/), [Bower](http://bower.io/), [Yeoman](http://yeoman.io/), ...

## [Installation](https://nodejs.org/en/download/package-manager/)
1. Download and execute the node v4.x setup script  
`curl --silent --location https://deb.nodesource.com/setup_4.x | sudo bash -`
2. Install Node.js using apt-get  
`sudo apt-get install nodejs`
3. Test the installation by requesting the version  
`node -v`

## [v5.0.0 and onwards](https://nodejs.org/en/blog/community/node-v5/)
Node.js v5.0.0 ships with npm version 3 and an updated version of the V8 JavaScript engine which supports `new.target` and the `spread` operator. A more detailed changelog can be found [here](https://nodejs.org/en/blog/release/v5.0.0/).  
From now on Node.js will have [two release lines](https://medium.com/@nodesource/essential-steps-long-term-support-for-node-js-8ecf7514dbd#.82dmqtikq). The Long Term Support (LTS) release line on the one hand will focus on stability and security. This release line will always have an even major version number. At the moment the LTS release line is at version 4, the next LTS release line will be version 6. The Stable release line on the other hand will be updated at a much higher pace. This release line will always have odd major version numbers. The LTS line is intended for environments where it's hard to continually upgrade. The Stable line can be used in environments where it is easy to upgrade to a new version, e.g. when you are using Node.js for front-end toolchains.

1. Remove v4.2.x  
`sudo apt-get remove nodejs`
2. Download and execute the node v5.x setup script  
`curl --silent --location https://deb.nodesource.com/setup_5.x | sudo bash -`
3. Install Node.js using apt-get  
`sudo apt-get install nodejs`
4. Test the installation by requesting the version  
`node -v`
