Learn to set up a project in [Visual Studio Code](https://code.visualstudio.com/) to create an [Adobe AIR](https://airsdk.harman.com) application that runs on mobile operating systems, including Android and iOS.

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Choose an ActionScript SDK for your workspace.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code)

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"config": "airmobile",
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

## Native extensions

If your Adobe AIR application requires native extensions, you need to configure them using two fields in [*asconfig.json*](asconfig.json). In the `airOptions` section, add the folder containing your ANEs to the [`extdir`](asconfig.json#extdir) field. Additionally, add each *.ane* file from the same folder to the [`library-path`](asconfig.json#library-path) compiler option.

``` json5
{
	"compilerOptions": {
		"library-path": [
			"path/to/native_extensions/ExampleA.ane",
			"path/to/native_extensions/ExampleB.ane"
		]
	},
	"airOptions": {
		"extdir": [
			"path/to/native_extensions"
		]
	}
}
```

> Some ActionScript compilers require that you add each *.ane* file to `library-path` separately, while other compilers can also search for *.ane* files inside folders. For maximum compatibility, it's better to specify individual *.ane* files in the `library-path`.

Additionally, don't forget to add each native extension's ID to your Adobe AIR application descriptor XML file.

```xml
<extensions>
	<extensionID>com.example.MyCoolNativeExtension</extensionID>
</extensions>
```

## Debugging Setup

See the following pages for complete details about debugging:

* [Debug an Adobe AIR mobile application in the simulator](Debug-an-Adobe-AIR-mobile-application-with-Visual-Studio-Code)
* [Debug an Adobe AIR mobile application on an iOS or Android device](Debug-an-Adobe-AIR-application-running-on-a-mobile-device-with-Visual-Studio-Code)

## Packaging Setup

To export a release build of our AIR application that may be submitted to app stores, we first need to configure the [AIR Developer Tool (adt)](https://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7fd9.html) options. We're going to add a new [`airOptions`](asconfig.json#adobe-air-options) section in [*asconfig.json*](asconfig.json):

``` json
{
	"config": "airmobile",
	"compilerOptions": {
		"source-path": [
			"src"
		],
		"output": "bin/Main.swf"
	},
	"mainClass": "Main",
	"application": "src/Main-app.xml",
	"airOptions": {
	}
}
```

First, we need to specify the output path for the Android *.apk* and iOS *.ipa* files:

``` json
"airOptions": {
	"android": {
		"output": "bin/Main.apk"
	},
	"ios": {
		"output": "bin/Main.ipa"
	}
}
```

When a project targets multiple platforms, you may create separate sections for each platform to specify different options. In this case, we create separate `android` and `ios` sections since the output file names must be different.

Next, we need to specify the [signing options](https://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7f72.html), such as the type of certificate and its path on the filesystem:

``` json
"airOptions": {
	"android": {
		"output": "bin/Main.apk",
		"signingOptions": {
			"storetype": "pkcs12",
			"keystore": "android_certificate.p12"
		}
	},
	"ios": {
		"output": "bin/Main.ipa",
		"signingOptions": {
			"storetype": "pkcs12",
			"keystore": "ios_certificate.p12",
			"provisioning-profile": "example.mobileprovision"
		}
	}
}
```

> **Note:** We don't specify the certificate password in *asconfig.json*. We'll be asked for the password later!

Finally, we may have some files (and folders) to add to the package, including icons and other assets.

``` json
"airOptions": {
	"android": {
		"output": "bin/Main.apk",
		"signingOptions": {
			"storetype": "pkcs12",
			"keystore": "android_certificate.p12"
		}
	},
	"ios": {
		"output": "bin/Main.ipa",
		"signingOptions": {
			"storetype": "pkcs12",
			"keystore": "ios_certificate.p12",
			"provisioning-profile": "example.mobileprovision"
		}
	},
	"files": [
		{
			"file": "icons/icon48.png",
			"path": "icon48.png"
		},
		{
			"file": "icons/icon128.png",
			"path": "icon128.png"
		}
	]
}
```

The `file` property refers to the location of a file (or folder) on your computer's local filesystem. The `path` property is the directory where it will be added to the application package. We'll add these icons to the root of the package.

> Unlike the previous Adobe AIR options, we didn't place `files` inside the `android` or `ios` sections. We could have done that, if each platform needed a different set of assets. However, in many cases, the same assets should be included on all platforms.

See [How to package an Adobe AIR application in Visual Studio Code](Package-an-Adobe-AIR-application-in-Visual-Studio-Code) to learn how run a task to package your application using these new options.

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Debug an Adobe AIR mobile application (Simulator)](Debug-an-Adobe-AIR-mobile-application-with-Visual-Studio-Code)
* [Debug an Adobe AIR mobile application (Device)](https://github.com/BowlerHatLLC/vscode-nextgenas/wiki/Debug-an-Adobe-AIR-application-running-on-a-mobile-device-with-Visual-Studio-Code)
* [Package an Adobe AIR application in Visual Studio Code](Package-an-Adobe-AIR-application-in-Visual-Studio-Code)