1. Create a new ActionScript project targeting [Adobe AIR for mobile](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms).

1. In Visual Studio Code, open the **View** menu and select **Debug**. Alternatively, click the debug icon on the sidebar, or use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> on macOS).

1. Click the gear ⚙︎ icon to configure the launch configurations for your workspace.

1. When prompted to **Select Environment**, choose **SWF**.

	-----

	If [*.vscode/launch.json*](launch.json-fields-for-SWF-debugging) already exists in your workspace, you will not be asked to specify the environment. Instead, the existing file will open. You may click the **Add Configuration** button to add a new SWF debugging configuration to the existing file. Several default snippets are available, depending on which Adobe Flash runtime you are targeting.

	-----

1. A new editor will open with a [*launch.json*](launch.json-fields-for-SWF-debugging) file that looks something like this:

	``` json5
	{
		// Use IntelliSense to learn about possible SWF debug attributes.
		// Hover to view descriptions of existing attributes.
		// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
		"version": "0.2.0",
		"configurations": [
			{
				"type": "swf",
				"request": "launch",
				"name": "Launch SWF"
			},
			{
				"type": "swf",
				"request": "attach",
				"name": "Attach SWF"
			}
		]
	}
	```

1. To debug on a mobile device, we'll need to add a couple of new launch configurations to this file.

	``` json5
	{
		"type": "swf",
		"request": "attach",
		"name": "Install and Attach (iOS)",
		"platform": "ios"
	}
	```

	``` json5
	{
		"type": "swf",
		"request": "attach",
		"name": "Install and Attach (Android)",
		"platform": "android"
	}
	```

1. [Package the Adobe AIR application](Package-an-Adobe-AIR-application-in-Visual-Studio-Code). It must be a debug build for either iOS or Android.

1. Ensure that one of the new **Install and Attach** configurations is selected is the **Debug** sidebar, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

1. When your app is finished installing, it will launch automatically on Android. On iOS, you will need to manually launch your application before the debugger will connect.

## USB Debugging

By default, attaching the debugger to an Adobe AIR application that is running on a mobile device will attempt to connect over wifi. To debug over USB instead, you must modify a couple of fields in your configuration files.

In [*asconfig.json*](asconfig.json), set the `listen` field in the [`ios`](asconfig.json#ios-options) or [`android`](asconfig.json#android-options) section to `true`:

``` json5
{
	"airOptions": {
		"ios": {
			"listen": true
		},
		"android": {
			"listen": true
		}
	}
}
```

In [*launch.json*](launch.json-fields-for-SWF-debugging), set the [`connect`](launch.json-fields-for-SWF-debugging#connect) field to `true`:

``` json5
{
	"type": "swf",
	"request": "attach",
	"name": "Attach SWF",
	"connect": true,
	"platform": "android"
}
```

Be sure to set the [`platform`](launch.json-fields-for-SWF-debugging#platform) field in *launch.json* to either `"ios"` or `"android"`, depending on which type of device you have connected over USB. This will automatically install the application on your mobile devices when the debugger starts.

## Build automatically before debugging

Instead of packaging your AIR app manually before debugging, you can configure [*launch.json*](launch.json-fields-for-SWF-debugging) to run a task automatically when you start the debugger.

If you set the `preLaunchTask` field in [*launch.json*](launch.json-fields-for-SWF-debugging) to the same value as the `identifier` field of one of the tasks defined in [*tasks.json*](Build-an-ActionScript-project-in-Visual-Studio-Code#set-the-default-build-task), it will automatically run that task before installing the app and debugging.

In the following *tasks.json*, we have some tasks to package a debug build for iOS or Android, and each one has an identifier:

``` json5
{
	"version": "2.0.0",
	"tasks": [
		{
			"identifier": "build-debug-ios",	
			"type": "actionscript",
			"air": "ios",
			"debug": true
		},
		{
			"identifier": "build-debug-android",	
			"type": "actionscript",
			"air": "android",
			"debug": true
		}
	]
}
```

Specify that identifier as the `preLaunchTask` in [*launch.json*](launch.json-fields-for-SWF-debugging) to run that task automatically when launching in the debugger:

``` json5
{
	"version": "0.2.0",
	"configurations": [
		{
			"type": "swf",
			"request": "attach",
			"name": "Install and Attach (iOS)",
			"platform": "ios",
			"preLaunchTask": "build-debug-ios"
		},
		{
			"type": "swf",
			"request": "attach",
			"name": "Install and Attach (Android)",
			"platform": "android",
			"preLaunchTask": "build-debug-android"
		}
	]
}
```

## Further Reading

* [launch.json fields for SWF debugging](launch.json-fields-for-SWF-debugging)
* [Debugging in Visual Studio Code (visualstudio.com)](https://code.visualstudio.com/docs/editor/debugging)
* [Installing AIR and AIR applications on mobile devices (adobe.com)](https://help.adobe.com/en_US/air/build/WSfffb011ac560372f-5d0f4f25128cc9cd0cb-7ff6.html)