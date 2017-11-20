1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Choose an ActionScript SDK for your workspace.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code)

1. Create a file named [*asconfig.json*](asconfig.json) at the root of your project, and add the following content:

	``` json
	{
		"compilerOptions": {
			"output": "bin/Main.swf"
		},
		"files":
		[
			"src/Main.as"
		]
	}
	```

	Note: If you are compiling your SWF with Apache FlexJS, you should specify the [`targets` compiler option](https://github.com/BowlerHatLLC/vscode-nextgenas/wiki/asconfig.json#targets). Compiling with other SDKs does not require `targets` to be specified.

1. Create directory named *src*.

1. Inside *src*, create a file named *Main.as*, and add the following code:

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

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Debug a SWF in the standalone Adobe Flash Player](Debug-a-SWF-in-the-standalone-Adobe-Flash-Player-with-Visual-Studio-Code)
* [Debug a SWF embedded in HTML](Debug-a-SWF-embedded-in-HTML-with-Visual-Studio-Code)