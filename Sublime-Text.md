[Sublime Text](http://www.sublimetext.com/) is an advanced text editor that supports many programming languages. It has a big community and a bunch of plugins available for download to extend it to be much more than just a text editor. I was doubting between using [WebStorm](https://www.jetbrains.com/webstorm/) and [Sublime Text](http://www.sublimetext.com/) for this project. In the end I choose to use Sublime Text because WebStorm only has a free 30-day trial and because I am currently already using [IntelliJ](https://www.jetbrains.com/idea/) at work. So I want to try Sublime Text and check out its possibilities for front-end development.

## Installation
### Sublime Text 2
1. Add the repository containing Sublime Text 2 to apt-get  
`sudo add-apt-repository ppa:webupd8team/sublime-text-2`
2. Update apt-get  
`sudo apt-get update`
3. Install Sublime Text 2  
`sudo apt-get install sublime-text`

### Upgrade to Sublime Text 3
After a couple of weeks of using Sublime Text 2 I couldn't open it anymore because it kept crashing on startup. That's when I decided to upgrade to Sublime Text 3.

1. Remove Sublime Text 2  
`sudo apt-get remove sublime-text`
2. Remove the repository containing Sublime Text 2 from apt-get  
`sudo add-apt-repository --remove ppa:webupd8team/sublime-text-2`
3. Add the repository containing Sublime Text 3 to apt-get  
`sudo add-apt-repository ppa:webupd8team/sublime-text-3`
4. Update apt-get  
`sudo apt-get update`
5. Install Sublime Text 3  
`sudo apt-get install sublime-text-installer`

## Package Manager
Sublime Text has a bunch of extra packages that can be added to extend its functionality. An overview of all those packages can be found [here](https://packagecontrol.io/).

### Installation
Before it is possible to install and use all these new packages it is necessary to [install the package manager](https://packagecontrol.io/installation) in Sublime Text.

1. Open the Sublime Text console: `CTRL + ²`
2. Paste the installation command in the console
3. Restart Sublime Text (a couple of times)

### Package Installation
On the [package control website](https://packagecontrol.io/search) you can search for packages and sort them the way you want to, in order to find what you're looking for. When you found the package you want to install you go back to Sublime Text.

1. Open command palette `CTRL + SHIFT + P`
2. Search `Install Package`
3. Search the package you want to uninstall
4. Restart Sublime Text

Uninstalling a package is very similar.

1. Open command palette `CTRL + SHIFT + P`
2. Search `Remove Package`
3. Search the package you want to install
4. Restart Sublime Text

## Settings
### Spell Checking
[Spell checking](https://www.sublimetext.com/docs/2/spell_checking.html) is disabled by default in Sublime Text. There are two settings the can be used to configure spell checking. You can add them to your user settings file to enable spell checking.

* `"spell_check": true`: enable/disable spell checking
* `"dictionary": "Packages/Language - English/en_US.dic"`: choose the dictionary to use

## Packages
### [Markdown Editing](https://packagecontrol.io/packages/MarkdownEditing)
This package adds markdown syntax highlighting and editing features to markdown files. You can set your user settings in `MarkdownEditing Settings - User`. I prefer the dark colour scheme and line numbers in the gutter.  

	{
		"color_scheme": "Packages/MarkdownEditing/MarkdownEditor-Dark.tmTheme",  
		"line_numbers": true
	}

When you've installed Markdown Editing and restart Sublime Text it is possible you get following [error](https://github.com/SublimeText-Markdown/MarkdownEditing/issues/205):

    Error loading syntax file
    "Package/Markdown/Markdown.tmLanguage": Unable to open Package/Markdown/Markdown.tmLanguage

The reason for this error is that there is a default package called Markdown in Sublime Text which is disabled when you install Markdown Editing. If you already opened a markdown file before installing Markdown Editing, Sublime Text will still try to use the cached syntax parser which is now disabled. To solve this issue simply reopen the markdown file.

### [Markdown Preview](https://packagecontrol.io/packages/Markdown%20Preview)
Markdown Preview allows you to build your markdown file and show the result locally in the browser. 
To preview the current markdown search `Markdown Preview` in the command palette and select the preview style of your liking. You can also bind a certain key combination for faster access. This can be done by adding the following in the `Preferences: Key Binding - User` file.

    { 
        "keys": ["alt+m"],
        "command": "markdown_preview", 
        "args": {"target": "browser", "parser": "github"} 
    }

To configure the package to parse your files as GitHub Flavored Markdown using the GitHub API add the following settings to your Markdown Preview user settings. It is necessary to add a GitHub token linked to your account if you want to use the GitHub API more than sixty times per day. You can create a token that just has public access to your account.

    {
        "parser": "github",
        "github_mode": "gfm",
        "github_oauth_token": "generated token"
    }

### [Live Reload](https://packagecontrol.io/packages/LiveReload) (ST2 only)
Live reload will make your life a whole lot easier by automatically reloading files in the browser when you have edited and saved them in Sublime Text. It works well together with Markdown Preview.

### [Solarized Color Scheme](https://packagecontrol.io/packages/Solarized%20Color%20Scheme) (Default in ST3)
The solarized color scheme will make the solarized colour set available in Sublime Text. Install it and select it as colour scheme in the preferences.

### [EditorConfig](https://packagecontrol.io/packages/EditorConfig)
EditorConfig will read the `.editorconfig` file in your project and apply the configurations to your files automatically.

### [SideBarEnhancements](https://packagecontrol.io/packages/SideBarEnhancements)
This plug-in does exactly what its name tels us. It enhances the sidebar by adding a bunch of new options when you right click on a file or folder.

### [GitGutter](https://packagecontrol.io/packages/GitGutter)
GitGutter is a great package which will show small icons in the gutter indication which lines changed in your working copy compared to the remote repository.

### [JSONLint](https://packagecontrol.io/packages/JSONLint)
JSONLint will annotate issues in your JSON files.

### [HTML-CSS-JS Prettify](https://packagecontrol.io/packages/HTML-CSS-JS%20Prettify)
This package adds a formatter for HTML, CSS, JavaScript and JSON to you Sublime Text. It makes use of some Node based packages so it is necessary to have Node.js installed. Use `CTRL + SHIFT + H` to prettify a file. To have decent formatting of `<script>` in html change the following option.
``` json
"indent_scripts": "normal"
```

You can enable formating on save in the settings `HtmlPrettify - Set Plugin options`. It is also possible to override the default formatting settings and to specify which file extensions to apply the formatting to.

### [Travis YML Lint](https://packagecontrol.io/packages/Travis%20YML%20Lint)
This package adds functionality to validate your `.travis.yml` files against [http://lint.travis-ci.org/](http://lint.travis-ci.org/) using `CTRL + ALT + T`. This key binding however opens the terminal in linux so it's better to override it with a user defined one, e.g. `CTRL + ALT + Y`.

### [Auto Save](https://packagecontrol.io/packages/auto-save)
When the auto save package is enabled it will automatically save files when modified after a set interval. By default the package is disabled so you have to enable it in `Auto-save settings - User`.
	
	{
	  "auto_save_on_modified": true,
	  "auto_save_delay_in_seconds": 5
	}

### [AngularJS](https://packagecontrol.io/packages/AngularJS)
The AngularJS package will add auto-completion for all Angular keywords as well as for custom directives and components. The shortcut `WIN + CTRL + L` allows you to search for the file containing the definition of a component. 

### [Angular Material Snippets](https://packagecontrol.io/packages/Angular%20Material%20Snippets)
This plug-in adds a set of angular material design snippets. Start typing `md-` and the set of available snippets is shown.

### [SublimeLinter](https://packagecontrol.io/packages/SublimeLinter)
SublimeLinter is a linting framework for SublimeText 3. It doesn't contain any linter itself. These can be installed separately.
#### [SublimeLinter-eslint](https://packagecontrol.io/packages/SublimeLinter-contrib-eslint)
Make sure `eslint` is installed globally or locally using npm. If linting does not seem to work open the console using `CTRL + ²` to check for error messages. If Sublime can not find eslint on the path. Add the following to the user's SublimeLinter settings.

``` json
{
	"paths": {
		"linux": ["~/.npm_global/bin"]
	}
}
```

## [Sublimerge](https://packagecontrol.io/packages/Sublimerge%20Pro)
http://www.sublimerge.com/docs
http://www.sublimerge.com
add following to `~/.gitconfig` to use sublimerge as diff and merge tool
``` bash
[merge]
	tool = sublimerge

[mergetool "sublimerge"]
	cmd = subl -n --wait \"$REMOTE\" \"$BASE\" \"$LOCAL\" \"$MERGED\" --command \"sublimerge_diff_views\"
	trustExitCode = false

[diff]
	tool = sublimerge

[difftool "sublimerge"]
	cmd = subl -n --wait \"$REMOTE\" \"$LOCAL\" --command \"sublimerge_diff_views {\\\"left_read_only\\\": true, \\\"right_read_only\\\": true}\"
```

## Tips
### Multiple Folder Project
Sometimes you project exists of multiple folders which you want to see as root folder in your Sublime Text project window. To achieve this go to `Project -> Add Folder To Project ...` and add all necessary folders to your project.

### Exclude Files/Folders from Goto Anything
It is annoying when 'Goto Anything' (`CTRL + P`) list files in folders such as `bower_components`, `node_modules` and `dist`. To disable searching in these folders but still showing them in the sidebar you can make use of he `binary_file_patterns` options. You can configure both files and folders you don't want to search for in your `user settings`.

``` json
{
	"binary_file_patterns": [	
		"*.jar",
		"bower_components/*",
		"dist/*",
		"node_modules/*"
	]
}
```

## Shortcuts
An overview of the default key bindings can be found in `Preferences: Key Binding - Default`. You can add your own key bindings in `Preferences: Key Binding - User`.

### Default
* `CTRL + P`: go to anything, type part of the file name to open it, type `@` to jump to symbols, `#` to search within the file and `:` to go to a line number
* `CTRL + SHIFT + P`: open command palette to search for certain functionality
* `CTRL + K, CTRL + B`: toggle side panel
* `CTRL + SHIFT + H`: Prettify HTML, CSS, JavaScript or JSON file (HTML-CSS-JS Prettify)
* `WIN + CTRL + L`: go to angular definition

### User
`ALT + M`: show markdown preview

    { 
        "keys": ["alt+m"], 
        "command": "markdown_preview", 
        "args": {"target": "browser", "parser": "github"} 
    }

`CTRL + K, CTRL + M`: toggle minimap  

    { 
        "keys": ["ctrl+k", "ctrl+m"], 
        "command": "toggle_minimap" 
    }

`CTRL + ALT + Y`: validate `.travis.yml` file
	
	{
        "keys": ["ctrl+alt+y"],
        "command": "lint_travis_yml"
    }
