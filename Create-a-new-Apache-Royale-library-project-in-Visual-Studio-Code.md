Learn to set up a project in [Visual Studio Code](https://code.visualstudio.com/) to create a SWC library for [Apache Royale](https://royale.apache.org).

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Choose an ActionScript SDK for your workspace.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code)

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"type": "lib",
		"compilerOptions": {
			"targets": [
				"SWF",
				"JSRoyale"
			],
			"source-path": [
				"src"
			],
			"include-sources": [
				"src"
			],
			"output": "bin/MyLibrary.swc"
		}
	}
	```

	In addition to `include-sources`, you may also use the `include-classes` or `include-namespaces` compiler options to include code in your library. See [Library Compiler Options for asconfig.json](asconfig.json#library-compiler-options) for details.

	If you need to set the [`config`](asconfig.json#config) field to `"js"`, you must replace the `"JSRoyale"` target with `"JS"` instead. Similarly, when using the config value `"node"`, replace the `"JSRoyale"` target with `"JSNode"`.

1. Create directory named *src*.

1. Inside *src*, create any classes that you want to include in the library SWC.

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)