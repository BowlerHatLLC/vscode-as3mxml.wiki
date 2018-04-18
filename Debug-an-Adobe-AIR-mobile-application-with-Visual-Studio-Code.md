1. Create a new ActionScript project targeting [Adobe AIR for mobile](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms).

1. In Visual Studio Code, open the **View** menu and select **Debug**. Alternatively, click the debug icon on the sidebar, or use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> on macOS).

1. Click the gear ⚙︎ icon to configure the launch configurations for your workspace.

1. When prompted to **Select Environment**, choose **SWF**.

	-----

	If *.vscode/launch.json* already exists in your workspace, you will not be asked to specify the environment. Instead, the existing file will open. You may click the **Add Configuration** button to add a new SWF debugging configuration to the existing file. Several default snippets are available, depending on which Adobe Flash runtime you are targeting.

	-----

1. A new editor will open with a *launch.json* file that looks something like this:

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

	We'll be using the **Launch SWF** debug configuration in a moment.

1. Specify some extra launch configuration options to simulate a mobile device in the AIR Debug Launcher:

	``` json5
	{
		"type": "swf",
		"request": "launch",
		"name": "Launch SWF",
		"profile": "mobileDevice",
		"screensize": "iPhoneRetina",
		"screenDPI": 326,
		"versionPlatform": "IOS"
	}
	```

	Setting the `profile` option to `"mobileDevice"` is required for all mobile projects. The other three options, `screensize`, `screenDPI` and `versionPlatform`, may be customized to simulate a variety of mobile devices. See [launch.json configuration settings for simulating common mobile devices in Adobe AIR](launch.json-configuration-settings-for-simulating-common-mobile-devices-in-Adobe-AIR) for some sample configuration options to use.

1. [Run the build task](Build-an-ActionScript-project-in-Visual-Studio-Code) with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Ensure that the **Attach SWF** configuration is selected is the **Debug** sidebar, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure *launch.json* to build your project automatically when you ask it to start debugging.

If you set the `preLaunchTask` field in *launch.json* to the same value as the `identifier` field of the [default build task from *tasks.json*](Build-an-ActionScript-project-in-Visual-Studio-Code#set-the-default-build-task), it will automatically run that task before debugging.

> **Warning:** If you're compiling debug builds using the [*Quick Compile & Debug* command](Quicker-debugger-builds-for-ActionScript-projects-in-Visual-Studio-Code), **DO NOT** use `preLaunchTask`. It will cause your project to build twice before starting the debugger, which won't be very "quick" at all! 😄

In the following *tasks.json*, the default build task has a `"build-debug"` identifier:

``` json5
{
	// See https://go.microsoft.com/fwlink/?LinkId=733558
	// for the documentation about the tasks.json format
	"version": "2.0.0",
	"tasks": [
		{
			"identifier": "build-debug",	
			"type": "actionscript",
			"debug": true,
			"group": {
				"kind": "build",
				"isDefault": true
			}
		}
	]
}
```

Specify that identifier as the `preLaunchTask` in *launch.json* to run that task automatically when launching in the debugger:

``` json5
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"preLaunchTask": "build-debug"
}
```

## Native Extensions

If your Adobe AIR mobile application requires native extensions, you can specify the `extdir` field in *launch.json* to give the AIR Debug Launcher (ADL) access to your *unpackaged* native extensions:

``` json5
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"profile": "mobileDevice",
	"screensize": "iPhoneRetina",
	"screenDPI": 326,
	"versionPlatform": "IOS",
	"extdir": "path/to/unpackaged_anes"
}
```

Unpackaged native extensions are ANE files that have been unzipped for development. Each unpackaged native extension should appear in its own separate subdirectory of the location that you pass to the `extdir` field in *launch.json*.

For more details about unpackaged native extensions, find the documentation for *-extdir* in [Building Adobe AIR Applications: AIR Debug Launcher (ADL)](https://help.adobe.com/en_US/air/build/WSfffb011ac560372f-6fa6d7e0128cca93d31-8000.html).

## Further Reading

* [Visual Studio Code: Debugging (visualstudio.com)](https://code.visualstudio.com/docs/editor/debugging)
* [Building Adobe AIR Applications: AIR Debug Launcher (ADL) (adobe.com)](http://help.adobe.com/en_US/air/build/WSfffb011ac560372f-6fa6d7e0128cca93d31-8000.html)
* [launch.json configuration settings for simulating common mobile devices in Adobe AIR](launch.json-configuration-settings-for-simulating-common-mobile-devices-in-Adobe-AIR)