## Latex

![](https://github.com/JuliaEditorSupport/julia-vscode-documentation/blob/master/media/latex.gif)

# Gallery

Here is a collection of user-shared snippets.
You can follow [this guide](https://code.visualstudio.com/docs/editor/userdefinedsnippets#_creating-your-own-snippets) to add your own snippets.

### function declaration with ending comment

Author: [Iblis Lin](https://github.com/iblis17)

```json
	"Function Declaration": {
		"prefix": "function",
		"body": [
			"function ${1:name}($2)",
			"\t$0",
			"end  # function ${1:name}"
		],
		"description": "Function declaration with ending comment"
	},
	"Macro Declaration": {
		"prefix": "macro",
		"body": [
			"macro ${1:name}($2)",
			"\t$0",
			"end  # macro ${1:name}"
		],
		"description": "Macro declaration with ending comment"
	}
```

![](https://user-images.githubusercontent.com/761623/32606112-f8a216fc-c58e-11e7-8bb2-966f394536de.gif)

----
