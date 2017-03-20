-----

For Apache FlexJS, see [Create a project that targets the FlexJS framework](https://github.com/BowlerHatLLC/vscode-nextgenas/wiki/Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-FlexJS) instead. The instructions below explain how to create a project for the classic Apache Flex SDK that runs on the Adobe Flash runtimes only.

-----

1. [Install the NextGen ActionScript extension for Visual Studio Code](Install-the-NextGen-ActionScript-extension).

1. [Install the Apache Flex SDK](http://flex.apache.org/installer.html).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. Open the **File** menu (On macOS, open the **Code** application menu) and go to **Preferences** → **Workspace Settings**, and add the following setting to the file:

	```
	nextgenas.sdk.framework: "path/to/flex/sdk"
	```

	Change the path to point to the location where you installed the Apache Flex SDK.

	Note: Don't pass the classic Flex SDK to the `nextgenas.sdk.editor` setting. `nextgenas.sdk.editor` must continue to point to an Apache FlexJS SDK.

1. Create a file named [`asconfig.json`](asconfig.json) at the root of your project, and add the following content:

	``` json
	{
		"config": "flex",
		"compilerOptions": {
			"debug": true,
			"output": "bin/Main.swf"
		},
		"files":
		[
			"src/Main.mxml"
		]
	}
	```

	An Adobe AIR project that targets desktop should set `config` to `"air"` instead, and a mobile project should set `config` to `"airmobile"`. Additionally, you should specify the path to your AIR application descriptor (which we'll create in a moment). Here's an example for an AIR desktop project:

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
			"src/Main.mxml"
		]
	}
	```

1. Create directory named `src`.

1. Inside `src`, create a file named `Main.mxml`, and add the following code:

	``` mxml
	<?xml version="1.0" encoding="utf-8"?>
	<s:Application xmlns:fx="http://ns.adobe.com/mxml/2009"
	   xmlns:s="library://ns.adobe.com/flex/spark"
	   xmlns:mx="library://ns.adobe.com/flex/mx">

		<s:layout>
			<s:BasicLayout/>
		</s:layout>

		<s:Label text="Hello World" horizontalCenter="0" verticalCenter="0"/>

	</s:Application>
	```

	Note: An Adobe AIR project that targets desktop should used `WindowedApplication` instead of `Application`.

1. If you are building an AIR application, then create an [AIR application descriptor](http://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7ff1.html) file named `Main-app.xml` inside `src`. AIR application descriptors may be configured with [many more elements](http://help.adobe.com/en_US/air/build/WSfffb011ac560372f2fea1812938a6e463-8000.html), but you can use the following simple content as a starting point:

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

* [Create `tasks.json` to compile an ActionScript project](Create-tasks.json-to-compile-an-ActionScript-project)
* [Debug an Adobe AIR mobile application](Debug-an-Adobe-AIR-mobile-application-with-Visual-Studio-Code)
* [Debug an Adobe AIR desktop application](Debug-an-Adobe-AIR-desktop-application-with-Visual-Studio-Code)
* [Debug a SWF in the standalone Adobe Flash Player](Debug-a-SWF-in-the-standalone-Adobe-Flash-Player-with-Visual-Studio-Code)
* [Debug a SWF embedded in HTML](Debug-a-SWF-embedded-in-HTML-with-Visual-Studio-Code)