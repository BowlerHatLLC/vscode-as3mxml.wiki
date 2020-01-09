With [Apache Royale](https://royale.apache.org), you aren't required to use the included framework or even necessarily target web browsers and HTML. You can also create a pure ActionScript project that gives you full access to **Node.js** APIs.

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Set your workspace's SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) to Apache Royale, if this SDK hasn't been discovered automatically. [Download Apache Royale here](https://royale.apache.org/download/), if you don't have it yet.

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"config": "node",
		"compilerOptions": {
			"source-path": [
				"src"
			]
		},
		"mainClass": "Main",
	}
	```

1. Create directory named *src*.

1. Inside *src*, create a file named *Main.as*, and add the following code:

	``` actionscript
	package
	{
		public class Main
		{
			public function Main()
			{
				console.log( "Hello Node " + process.version );
			}
		}
	}
	```

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Debug a transpiled ActionScript project with Node.js](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Node.js)