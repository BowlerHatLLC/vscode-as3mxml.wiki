----

**Warning:** The extension does not support MXML yet. IntelliSense and other features will be available when editing ActionScript files only. The extension also does not support ActionScript that appears in MXML `<fx:Script>` elements.

---

1. [Install the NextGen ActionScript extension for Visual Studio Code](Install-the-NextGen-ActionScript-extension).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. Create a file named [`asconfig.json`](asconfig.json) at the root of your project, and add the following content:

	``` json
	{
		"config": "flex",
		"compilerOptions": {
			"debug": true,
			"js-output-type": "flexjs"
		},
		"files":
		[
			"src/Main.mxml"
		]
	}
	```

1. Create directory named `src`.

1. Inside `src`, create a file named `Main.mxml`, and add the following code:

	``` mxml
	<?xml version="1.0" encoding="utf-8"?>
	<js:Application xmlns:fx="http://ns.adobe.com/mxml/2009"
		xmlns:js="library://ns.apache.org/flexjs/basic">
		<js:initialView>
			<js:View>
				<js:Label text="Hello World" x="100" y="100"/>
			</js:View>
		</js:initialView>
		<js:valuesImpl>
			<js:SimpleCSSValuesImpl />
		</js:valuesImpl>
	</js:Application>
	```

## Next Steps

* [Create `tasks.json` to compile an ActionScript project](Create-tasks.json-to-compile-an-ActionScript-project)
* [Debug a transpiled ActionScript project with Google Chrome](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Google-Chrome)
* [Debug a transpiled ActionScript project with Mozilla Firefox](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Mozilla-Firefox)