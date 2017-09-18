1. [Install the NextGen ActionScript extension for Visual Studio Code](Install-the-NextGen-ActionScript-extension).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Choose an ActionScript SDK for your workspace.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code)

1. Create a file named [*asconfig.json*](asconfig.json) at the root of your project, and add the following content:

	``` json
	{
		"type": "lib",
		"compilerOptions": {
			"source-path": [
				"src"
			],
			"include-sources": [
				"src"
			]
		}
	}
	```

1. Create directory named *src*.

1. Inside *src*, places any classes that you want to include in the library.

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)