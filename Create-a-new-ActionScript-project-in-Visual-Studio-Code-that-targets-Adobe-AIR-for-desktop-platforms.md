Learn to set up a project in Visual Studio Code to create an Adobe AIR application that runs on desktop operating systems, including Windows and macOS.

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Choose an ActionScript SDK for your workspace.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code)

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"config": "air",
		"compilerOptions": {
			"output": "bin/Main.swf"
		},
		"application": "src/Main-app.xml",
		"files": [
			"src/Main.as"
		]
	}
	```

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
			<content>[Path to content will be replaced by Visual Studio Code]</content>
			<visible>true</visible>
		</initialWindow>
	</application>
	```

	Be sure to update the version number in the namespace `http://ns.adobe.com/air/application/24.0` to match the version of Adobe AIR that you are targeting.

See [How to build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code) to learn how to run a task to compile the SWF file for your AIR application.

## Debugging Setup

See [How to debug an Adobe AIR desktop application](Debug-an-Adobe-AIR-desktop-application-with-Visual-Studio-Code) for complete details about debugging.

## Packaging Setup

To export a release build of our AIR application that may be installed by users, we first need to configure the [AIR Developer Tool (adt)](https://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7fd9.html) options. We're going to add a new [`airOptions`](asconfig.json#adobe-air-options) section in [*asconfig.json*](asconfig.json):

``` json
{
	"config": "air",
	"compilerOptions": {
		"output": "bin/Main.swf"
	},
	"application": "src/Main-app.xml",
	"files": [
		"src/Main.as"
	],
	"airOptions": {
	}
}
```

The content that we add to the `airOptions` section depends on the type of Adobe AIR desktop application that you want to package. Choose among the following desktop application types:

* [Shared Runtime](#shared-runtime)
* [Captive Runtime](#captive-runtime)
* [Native Installer](#native-installer)

### Shared Runtime

We can package a classic shared runtime application. That's the type of application with the *.air* file extension that can be installed on any desktop platform.

First, we need to specify the output path for the *.air* file:

``` json
"airOptions": {
	"output": "bin/Main.air"
}
```

Next, we need to specify the [signing options](https://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7f72.html), such as the type of certificate and its path on the filesystem:

``` json
"airOptions": {
	"output": "bin/Main.air",
	"signingOptions": {
		"storetype": "pkcs12",
		"keystore": "path/to/certificate.p12"
	}
}
```

> **Note:** We don't specify the certificate password in *asconfig.json*. We'll be asked for the password later!

Finally, we may have some files (and folders) to add to the package, including icons and other assets:

``` json
"airOptions": {
	"output": "bin/Main.air",
	"signingOptions": {
		"storetype": "pkcs12",
		"keystore": "path/to/certificate.p12"
	},
	"files": [
		{
			"file": "icons/icon48.png",
			"path": "."
		},
		{
			"file": "icons/icon128.png",
			"path": "."
		}
	]
}
```

The `file` property refers to the location of a file (or folder) on your computer's local filesystem. The `path` property is the directory where it will be added to the application package.

See [How to package an Adobe AIR application in Visual Studio Code](Package-an-Adobe-AIR-application-in-Visual-Studio-Code) to learn how run a task to package your application using these new options.

### Captive Runtime

*Under Construction*

### Native Installer

*Under Construction*

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Package an Adobe AIR application in Visual Studio Code](Package-an-Adobe-AIR-application-in-Visual-Studio-Code)
* [Debug an Adobe AIR desktop application](Debug-an-Adobe-AIR-desktop-application-with-Visual-Studio-Code)