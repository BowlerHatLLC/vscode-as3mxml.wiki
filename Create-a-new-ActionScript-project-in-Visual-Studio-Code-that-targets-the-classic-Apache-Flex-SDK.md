Learn to set up a project in [Visual Studio Code](https://code.visualstudio.com/) to create an [Apache Flex](https://flex.apache.org/) application that can run on Adobe AIR or Flash Player.

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. [Install the Apache Flex SDK](https://flex.apache.org/download-binaries.html) (or you may use the legacy [Adobe Flex SDK](https://gist.github.com/joshtynjala/4f0f702ce23dd741ce21dafd9faf8ee8) instead).

	> _Need help installing? See [How to install the Apache Flex SDK with Adobe AIR from HARMAN](https://joshblog.net/2024/how-to-install-apache-flex-with-adobe-air-from-harman/) for details._

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Set your workspace's SDK to the Flex SDK that you installed.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code)

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"compilerOptions": {
			"source-path": [
				"src"
			],
			"output": "bin/Main.swf"
		},
		"mainClass": "Main"
	}
	```

	An Adobe AIR project that targets desktop should set `config` to `"air"` instead, and a mobile project should set `config` to `"airmobile"`. Additionally, you should specify the path to your AIR application descriptor (which we'll create in a moment). Here's an example for an AIR desktop project:

	``` json
	{
		"config": "air",
		"compilerOptions": {
			"source-path": [
				"src"
			],
			"output": "bin/Main.swf"
		},
		"mainClass": "Main",
		"application": "src/Main-app.xml"
	}
	```

1. Create directory named *src*.

1. Inside *src*, create a file named *Main.mxml*, and add the following code:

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

1. If you are building an AIR application, then create an [AIR application descriptor](http://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7ff1.html) file named *Main-app.xml* inside *src*. AIR application descriptors may be configured with [many more elements](http://help.adobe.com/en_US/air/build/WSfffb011ac560372f2fea1812938a6e463-8000.html), but you can use the following simple content as a starting point:

	``` xml
	<?xml version="1.0" encoding="utf-8" ?> 
	<application xmlns="http://ns.adobe.com/air/application/24.0"> 
		<id>com.example.Main</id> 
		<versionNumber>0.0.0</versionNumber> 
		<filename>Main</filename> 
		<name>Main</name> 
		<initialWindow>
			<content>[Path to content will be replaced by Visual Studio Code]</content> 
			<visible>true</visible>
		</initialWindow>
	</application>
	```

	Be sure to update the version number in the namespace `http://ns.adobe.com/air/application/24.0` to match the version of Adobe AIR that you are targeting.

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Debug an Adobe AIR mobile application](Debug-an-Adobe-AIR-mobile-application-with-Visual-Studio-Code)
* [Debug an Adobe AIR desktop application](Debug-an-Adobe-AIR-desktop-application-with-Visual-Studio-Code)
* [Debug a SWF in the standalone Adobe Flash Player](Debug-a-SWF-in-the-standalone-Adobe-Flash-Player-with-Visual-Studio-Code)
* [Debug a SWF embedded in HTML](Debug-a-SWF-embedded-in-HTML-with-Visual-Studio-Code)

## Additional Links

* [Where to download old versions of the Adobe Flex SDK](https://joshblog.net/2014/download-legacy-adobe-flex-sdk-versions/)
* [How to install Apache Flex with Adobe AIR from HARMAN](https://joshblog.net/2024/how-to-install-apache-flex-with-adobe-air-from-harman/)