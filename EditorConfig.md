[EditorConfig](http://editorconfig.org/) helps keeping your coding style consistent across different text editors and IDEs. By defining your configurations in a `.editorconfig` file and committing it to the project repository, you can keep the code uniform. An overview of all possible configurations can be found [here](http://editorconfig.org/#file-format-details). Some text editors and IDEs support EditorConfig by default, others require a [plug-in](http://editorconfig.org/#download).

The `.editorconfig` file I use for the front-end food looks as follows:

	root = true

	[*]
	indent_style = tab
	end_of_line = lf
	charset = utf-8
	trim_trailing_whitespace = true
	insert_final_newline = true

	[*.md]
	trim_trailing_whitespace = false

	[*.yml]
	indent_style = space
	indent_size = 4

The `root = true` element tells the editor not to search further in parent folders for `.editorconfig` files. The configuration files are read top to bottom and the settings in the bottom files have precedence over those in the top files. Next the general settings follow, telling the editor to use tabs, line feeds, utf-8, ...
For [markdown](https://daringfireball.net/projects/markdown/) files whitespace at the of a line is not trimmed because this whitespace has a certain meaning, e.g. indicating text should not be on the same line. For [yaml](http://www.yaml.org/) files spaces have to be used to indent lines.
