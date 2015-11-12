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

## [EsLint](http://eslint.org/)

## [JSCS](http://jscs.info/)
 
## [Strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
