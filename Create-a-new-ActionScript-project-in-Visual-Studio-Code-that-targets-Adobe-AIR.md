1. [Install the NextGen ActionScript extension for Visual Studio Code](Install-the-NextGen-ActionScript-extension).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. Create a file named [`asconfig.json`](asconfig.json) at the root of your project, and add the following content:

	``` json
	{
		"config": "air",
		"compilerOptions": {
			"debug": true,
			"output": "bin/Main.swf"
		},
		"application": "src/Main-app.xml",
		"files":
		[
			"src/Main.as"
		]
	}
	```

	A mobile AIR project targeting iOS or Android should set `config` to `"airmobile"` instead. The `"air"` value is for a desktop AIR project that targets Windows or Mac.

1. Create directory named `src`.

1. Inside `src`, create a file named `Main.as`, and add the following code:

	``` actionscript
	package
	{
		import flash.display.Sprite;
		import flash.text.TextField;

		public class Main extends Sprite
		{
			public function Main()
			{
				var tf:TextField = new TextField();
				tf.text = "Hello World";
				addChild(tf);
			}
		}
	}
	```

1. Inside `src`, create a file named `Main-app.xml`, and populate with appropriate content for an [AIR application descriptor](http://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7ff1.html).

## Next Steps

* [Create `tasks.json` to compile an ActionScript project](Create-tasks.json-to-compile-an-ActionScript-project)
* [Debug an Adobe AIR desktop application](Debug-an-Adobe-AIR-desktop-application-with-Visual-Studio-Code)
* [Debug an Adobe AIR mobile application](Debug-an-Adobe-AIR-mobile-application-with-Visual-Studio-Code)