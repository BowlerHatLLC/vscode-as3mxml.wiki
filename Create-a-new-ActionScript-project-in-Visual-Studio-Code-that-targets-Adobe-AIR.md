1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Choose an ActionScript SDK for your workspace.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code)

1. Create a file named [*asconfig.json*](asconfig.json) at the root of your project, and add the following content:

	``` json
	{
		"config": "air",
		"compilerOptions": {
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

1. Inside *src*, create an [AIR application descriptor](http://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7ff1.html) file named *Main-app.xml*. AIR application descriptors may be configured with [many more elements](http://help.adobe.com/en_US/air/build/WSfffb011ac560372f2fea1812938a6e463-8000.html), but you can use the following simple content as a starting point:

	``` xml
	<?xml version="1.0" encoding="utf-8" ?> 
	<application xmlns="http://ns.adobe.com/air/application/24.0"> 
		<id>com.example.Main</id> 
		<versionNumber>0.0.0</versionNumber> 
		<filename>Main</filename> 
		<name>Main</name> 
		<initialWindow>
			<content>[Path to content will be replaced by asconfigc]</content> 
			<visible>true</visible>
		</initialWindow>
	</application>
	```

	Be sure to update the version number in the namespace `http://ns.adobe.com/air/application/24.0` to match the version of Adobe AIR that you are targeting.

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Debug an Adobe AIR desktop application](Debug-an-Adobe-AIR-desktop-application-with-Visual-Studio-Code)
* [Debug an Adobe AIR mobile application](Debug-an-Adobe-AIR-mobile-application-with-Visual-Studio-Code)