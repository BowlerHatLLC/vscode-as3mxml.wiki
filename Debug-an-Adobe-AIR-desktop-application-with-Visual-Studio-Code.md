## Prerequisites

* [Install the Debugger for SWF extension for Visual Studio Code](Install-the-Debugger-for-SWF-extension-for-Visual-Studio-Code)

## Debugging

1. Create a new ActionScript project targeting [Adobe AIR for desktop](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-desktop-platforms).

1. In Visual Studio Code, open the **Run** menu and select **Add Configuration…**.

1. When prompted to **Select Environment**, choose **SWF**.

	-----

	If [*.vscode/launch.json*](launch.json-fields-for-SWF-debugging) already exists in your workspace, you will be given a list of snippets to choose from instead. Select either **SWF: Launch Standalone SWF** or **SWF: Launch Adobe AIR desktop**.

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
			}
		]
	}
	```

1. [Run the build task](Build-an-ActionScript-project-in-Visual-Studio-Code) with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Open Visual Studio Code's **Run** menu, and select **Start Debugging**. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure [*launch.json*](launch.json-fields-for-SWF-debugging) to build your project automatically when start debugging in Visual Studio Code. By setting the `preLaunchTask` field in [*launch.json*](launch.json-fields-for-SWF-debugging) to the name of one of your workspace's tasks, it will automatically run that task before the debugger is launched.

> **Warning:** If you're compiling debug builds using the [*Quick Compile & Debug* command](Quicker-debugger-builds-for-ActionScript-projects-in-Visual-Studio-Code), **DO NOT** use `preLaunchTask`. It will cause your project to build twice before starting the debugger, which won't be very "quick" at all! 😄

If you have a [default build task](Build-an-ActionScript-project-in-Visual-Studio-Code#set-the-default-build-task) configured, the `preLaunchTask` field in [*launch.json*](launch.json-fields-for-SWF-debugging) should contain the `${defaultBuildTask}` token:

``` json5
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"preLaunchTask": "${defaultBuildTask}"
}
```

If you prefer, you can use the exact name of any of the [built-in tasks provided by the ActionScript & MXML extension](Tasks-for-ActionScript-and-MXML-in-Visual-Studio-Code):

``` json5
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"preLaunchTask": "ActionScript: compile debug - asconfig.json"
}
```

> You can find the complete list of tasks that are available in your workspace when you go to the **Terminal** menu and choose **Run Task...**.

## Further Reading

* [_launch.json_ fields for SWF debugging](launch.json-fields-for-SWF-debugging)
* [Debugging in Visual Studio Code (visualstudio.com)](https://code.visualstudio.com/docs/editor/debugging)
* [Building Adobe AIR Applications: AIR Debug Launcher (ADL) (adobe.com)](http://help.adobe.com/en_US/air/build/WSfffb011ac560372f-6fa6d7e0128cca93d31-8000.html)