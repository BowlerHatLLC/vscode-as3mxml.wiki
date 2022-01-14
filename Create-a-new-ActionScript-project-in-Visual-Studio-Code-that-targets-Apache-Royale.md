Learn to set up a project in [Visual Studio Code](https://code.visualstudio.com/) to create an [Apache Royale](https://royale.apache.org) application that can be deployed to the web.

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Set your workspace's SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) to Apache Royale, if this SDK hasn't been discovered automatically. [Download Apache Royale here](https://royale.apache.org/download/), if you don't have it yet.

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"compilerOptions": {
			"targets": [
				"JSRoyale"
			],
			"source-path": [
				"src"
			]
		},
		"mainClass": "Main"
	}
	```

1. Create directory named *src*.

1. Inside *src*, create a file named *Main.mxml*, and add the following code:

	``` mxml
	<?xml version="1.0" encoding="utf-8"?>
	<js:Application xmlns:fx="http://ns.adobe.com/mxml/2009"
		xmlns:js="library://ns.apache.org/royale/express">
		<js:initialView>
			<js:View>
				<js:Label text="Hello World" x="100" y="100"/>
			</js:View>
		</js:initialView>
	</js:Application>
	```

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Debug a transpiled ActionScript project with Google Chrome](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Google-Chrome)
* [Debug a transpiled ActionScript project with Mozilla Firefox](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Mozilla-Firefox)