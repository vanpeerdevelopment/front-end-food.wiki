A linter will indicate the usage of certain features in a programming language which could lead to bugs or issues. For JavaScript there are several different linters available.

## [JSLint](http://www.jslint.com/)
Douglas Crockford described in his book [JavaScript: The Good Parts](http://www.amazon.com/exec/obidos/ASIN/0596517742/wrrrldwideweb) a safe and good subset of JavaScript. Many of the features that were added to make JavaScript easier are often a source of bugs and unclarity. Douglas Crockford created [JSLint](http://www.jslint.com/help.html#what), a syntax checker and validator, which will notify you when you're using JavaScipt features outside the 'good parts'.
JSLint exists of a [fixed set of rules](http://www.jslint.com/help.html#global) which will be checked. When a file violates one of these rules you'll be notified which lines are violations. These set of rules is fixed and is not really configurable. If you don't agree or want to disable a certain rule, you're out of luck. 
There are only a few [directives](http://www.jslint.com/help.html#global) you can add at the beginning of a JS file to give JSLint some instructions.
* `/* global d3, ... */`  
All globals used in the JavaScript file can be listed in a globals directive to tell JSLint not to complain about them.
* `/* jslint es6, maxerr: 10, ... */`  
The jslint directive can be used to enable some options such as `es6` or the relax some rules.

## [JSHint](http://jshint.com/)
JSHint is similar to JSLint in purpose but is much more configurable. You can easily adjust it to your coding guidelines and environment. Options are passed to JSHint as `json` file or as `json` object. This can be done in several ways, hereunder ordered by priority.

1. `jshint --config ../path/to/config.json`
2. `jshintConfig` attribute in `package.json`
3. `.jshintrc` in file directory or any parent
4. `.jshintrc` in user's home directory	

Three different kinds of JSHint options exists. The first kind are [enforcing options](http://jshint.com/docs/options/#enforcing-options), when enabled JSHint will produce more warnings than default. The second kind are [relaxing options](http://jshint.com/docs/options/#relaxing-options), when enabled JSHint will produce less warnings than default. The last sort are [environment options](http://jshint.com/docs/options/#environments). The environment options are helpers to inform JSHint of a predefined set of allowed globals. At last it is also possible to add JSHint [directives](http://jshint.com/docs/) directly in files to enable certain options. This can be done by adding comments.

[ES2015](http://jshint.com/blog/new-lang-features/) will only be supported when all language expression proposals are ate stage 2.
## [EsLint](http://eslint.org/)

## [JSCS](http://jscs.info/)
 
## [Strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
