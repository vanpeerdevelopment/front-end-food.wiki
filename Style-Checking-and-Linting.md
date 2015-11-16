Style checking and linting tools can help you maintain a consistent code base and warn you for certain bad practices which could lead to bugs. Style checkers focus more on enforcing a style guide, whereas linters will indicate the usage of certain features in a programming language which could lead to bugs or issues.


## [JSCS](http://jscs.info/)
JSCS is a style checking tool which you can use to enforce your style guide. To configure your style guide you can configure a whole lot of [rules](http://jscs.info/rules) or make use of a [preset](http://jscs.info/overview#presets). A preset preconfigures the rules according to a certain style guide, e.g. [google's style guide](https://google.github.io/styleguide/javascriptguide.xml). You can override some of the preset rules if you want to diverge from the standard. Configuration options are passed to JSCS using a `json` file or object. This can be done in following ways ordered by priority.

1. `jscs --config ../path/to/config.json`
2. `jscsConfig` attribute in `package.json`
3. `.jscsrc` or `.jscs.json` in file directory or ancestor

Interesting [options](http://jscs.info/overview#options) are [presets](http://jscs.info/overview#preset), [excludeFiles](http://jscs.info/overview#excludefiles), [fileExtensions](http://jscs.info/overview#fileextensions), [esnext](http://jscs.info/overview#esnext). With this last option it is possible to check ES2015 files. Any code that is valid according to the babel parser can be processed.

Sometimes some (or all) rules are [not applicable](http://jscs.info/overview#error-suppression) or necessary. If a rule is never applicable you can omit it from your configuration file or explicitly set it to false. It is also possible to enable or disable some rules for specific parts of a certain file. This can be done using a combination of following comments: `// jscs: enable <rule, rule, ...>`, `// jscs: disable <rule rule ...>`, `// jscs:ignore <rule rule ...>`.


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
3. `.jshintrc` in file directory or any ancestor
4. `.jshintrc` in user's home directory	

Three different kinds of JSHint options exists. The first kind are [enforcing options](http://jshint.com/docs/options/#enforcing-options), when enabled JSHint will produce more warnings than default. The second kind are [relaxing options](http://jshint.com/docs/options/#relaxing-options), when enabled JSHint will produce less warnings than default. The last sort are [environment options](http://jshint.com/docs/options/#environments). The environment options are helpers to inform JSHint of a predefined set of allowed globals. At last it is also possible to add JSHint [directives](http://jshint.com/docs/) directly in files to enable certain options. This can be done by adding comments.

[ES2015](http://jshint.com/blog/new-lang-features/) will only be supported when all language expression proposals are ate stage 2.


## [ESLint](http://eslint.org/)
ESLint is both a linting and a style checking tool. It differs from JSLint and JSHint in its configurability. Every rule is completely pluggable and can be turned off or on, set to a warning or error. The default rules are written just like any other plug-in rule is. Next to the default rules you can easily load these plug-in rules too. ESLint even provides the possibility to [write your own rules](http://eslint.org/docs/developer-guide/working-with-rules).

### Installation
`npm install -g eslint`

### [Project Setup](http://eslint.org/docs/user-guide/getting-started)
Run `eslint --init` in the root of the project folder. ESLint will ask you a couple of questions about your project to generate an `.eslintrc` file. The generated file will look similar to the following JSON. Some rules and environments are configured with values you provided during `eslint --init`. The `.eslintrc` file is extending `eslint:recommended`. This means all [recommended rules](https://github.com/eslint/eslint/blob/master/conf/eslint.json) are enabled and will generate errors when violated.

``` json
{
    "rules": {
        "indent": [2, "tab"],
        "quotes": [2, "double"],
        "linebreak-style": [2, "unix"],
        "semi": [2, "always"]
    },
    "env": {
        "es6": true,
        "browser": true
    },
    "extends": "eslint:recommended"
}
```

### [.eslintrc](http://eslint.org/docs/user-guide/configuring)
#### [ecmaFeatures](http://eslint.org/docs/user-guide/configuring#specifying-language-options)
By default ESLint supports ECMAScript 5. To enable features of ECMAScript 6 or JSX add the `ecmaScript` object with a set of features to the `.eslintrc` file. Setting these language options helps ESLint determine what is a parsing error.

``` json
{
	"ecmaFeatures": {
        "arrowFunctions": true,
        "classes": true
    }	
}
```

#### [Parser](http://eslint.org/docs/user-guide/configuring#specifying-parser)
It is possible to configure the parser which will parse your JavaScript files and transform them into an AST for ESLint. Make sure you've got the parser installed as `npm` module. You can for instance use the [`babel-eslint`](https://www.npmjs.com/package/babel-eslint) parser. Enabling this parser allows you to lint all valid babel code. Some of the syntax nodes babel supports aren't supported by ESLint, e.g. `import`. `babel-eslint` solves this by transforming these nodes into nodes ESLint does understand. Make sure to disable to `strict` rule when using the `babel-eslint` parser. It is best to use this parser in combination with the [`esling-plugin-babel`](https://www.npmjs.com/package/eslint-plugin-babel). This plug-in reimplements problematic rules so they work correctly with ES2015. Make sure to disable the corresponding default rules.

``` json
{
	"parser": "babel-eslint"
}
```

#### [Environment](http://eslint.org/docs/user-guide/configuring#specifying-environments)
By defining in which your environment your application works, ESLint will allow a predefined set of globals. For testing it might be interesting to create a separate `.eslintrc` file which inherits from the project file but which enables the `jasmine`, `mocha` or `protractor` environment to make the testing globals available. There is is also an `es6` environment which will enable all ECMAScript 6 features except modules so you don't have to enable them all using `ecmaFeatures`.

``` json
{
	"env": {
		"es6": true
	}
}
```

#### [Globals](http://eslint.org/docs/user-guide/configuring#specifying-globals)
To avoid triggering the [`undef`](http://eslint.org/docs/rules/no-undef) rule when using global variables, you need to specify which globals are allowed. Setting `$` to `false` means the global can be used but not overwritten. Setting `d3` to `true` means the global can be used and overwritten.

``` json
{
	"globals": {
		"$": false,
		"d3": true
	}
}
```

#### [Plug-ins](http://eslint.org/docs/user-guide/configuring#configuring-plugins)
Extra rules can be defined in plug-ins. To be able to use a plug-in make sure it is installed using `npm`. [eslint-plugin-angular](https://github.com/Gillespie59/eslint-plugin-angular) adds a set of rules concerning angular. [`esling-plugin-babel`](https://www.npmjs.com/package/eslint-plugin-babel) reimplements some default rules to fix them for ES2015.

``` json
{
	"plugins": {
		"angular"
	}
}
```

#### [Rules](http://eslint.org/docs/user-guide/configuring#configuring-rules)
All bundled and custom [rules](http://eslint.org/docs/rules/) can be configured. You can configure whether a rule is switched on (`1`, `2`) or off (`0`), whether it generates warnings (`1`) or errors (`2`) and its options. Plug-in rules should be prefixed with `plugin-name/`.

``` json
{
	"rules": {
		"eqeqeq": 0,
		"curly": 2,
		"quotes": [1, "double"],
		"angular/controller-as": 2
	}
}
```

#### [Extending](http://eslint.org/docs/user-guide/configuring#extending-configuration-files)
It is possible to extend one ore more configuration files somewhere on the file system. 

``` json
{
	"extends": "./path/to/config/.eslintrc"
}
```

Besides this you can also extend a configuration which is installed using `npm`, e.g. [eslint-config-angular](https://github.com/dustinspecker/eslint-config-angular).

``` json
{
	"extends": "angular"
}
```

### [.eslintignore](http://eslint.org/docs/user-guide/configuring#ignoring-files-and-directories)
In your project's root folder you can add a `.eslintignore` file. This is a plain text file where each line is a glob pattern which should be ignored.

### [Configuration](http://eslint.org/docs/user-guide/configuring#using-configuration-files)
Place `"root": true` in your project root `.eslintrc` file to avoid searching in higher directories for configuration files. Multiple configuration files will be combined to the configuration applicable to a file in a certain directory. This is the complete list of possible configurations from highest to lowest priority.

1. Inline configuration
  1. `/* eslint-disable */`, `/* eslint-enable */` and `// eslint-disable-line`
  2. `/* global */`
  3. `/* eslint <rulename:> <level, options> */`
  4. `/* eslint-env */`
2. Command line options
  1. `--global`
  2. `--rule`
  3. `--env`
  4. `-c`, `--config`
3. Project-level
  1. `.eslintrc` in same directory as file
  2. `package.json` in same directory as file
  3. `.eslintrc` and `package.json` files in ancestor directories until `"root": true` is encountered or root is reached
  4. If 1 to 3 are not available `~/.eslintrc`


## [Strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
By enabling `strict mode` the browser will run scripts in a restricted variant of JavaScript. Strict mode has different semantics from normal code, e.g. throwing exceptions in some cases. Not all browsers support `strict mode` so it is important to know which browsers you have to support before relying on strict mode. Make sure to have a set of automated tests that you can run against the different browsers.
`strict mode` can be [enabled](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode#Invoking_strict_mode) for an entire script by placing `"use strict";` as first line of the script. Everything in the script will be executed in `strict mode`. Enabling it for entire scripts can lead to problems when different scripts are concatenated. It is better to enable `strict mode` for functions by putting `"use strict";` as first line in the function.
Enabling `strict mode` will do the following things.

1. [Convert mistakes into errors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode#Converting_mistakes_into_errors)  
  1. when creating a global variable
  2. when an assignment silently fails
  3. when deleting an undeletable property
  4. when defining duplicate parameter names
  5. when using octals
2. Prohibit certain features to improve [compiler optimizations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode#Simplifying_variable_uses)
3. Increase [security](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode#Securing_JavaScript) by prohibiting certain features
4. Prohibits syntax to be defined in [future versions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode#Paving_the_way_for_future_ECMAScript_versions)

`strict mode` prohibits certain JavaScript features. Some of them can be detected by doing static code analysis. Many linters have rules that cover what `strict mode` does partially. This way the code doesn't get even to the browser because the build will fail.

In ES2015 the body of a class declaration/expression will automatically be executed in `strict mode`. Most of the code I write is encapsulated in classes and exported as part of ES2015 modules. Because of this I don't explicitly use `strict mode` myself in scripts or functions.


## JSLint [vs](http://blog.lauritz.me/linting-javascript-in-2015/) JSHint [vs](http://www.sitepoint.com/comparison-javascript-linting-tools/) ESLint [vs](https://github.com/JSRocksHQ/harmonic/issues/122#issuecomment-78177273) JSCS
So many different options, but which one to choose.

| Tool   | Linter | Style Checker | ES2015 | Configurable | Extensible |
| ------ |:------:|:-------------:|:------:|:------------:|:----------:|
| JSLint | X      |               | X      |              |            |
| JSHint | X      |               |        | X            |            |
| ESLint | X      | X             | X      | X            | X          |
| JSCS   |        | X             | X      | X            | X          |

The most complete and configurable tool is ESLint, it lints your code and checks the code style and supports ES2015 and ... It offers more than JSHint and JSCS combined and is faster. Only one extra configuration file and build plug-in is needed to add both linting and style checking. If you only want to do linting and don't need ESLint's configurability and ES2015 support JSHint is also a good option. If you only want to check your code's style go for JSCS.
