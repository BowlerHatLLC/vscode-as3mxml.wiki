## Prerequisites

Before debugging a SWF file, you will need to download a special version of the Adobe Flash Player that supports debugging. Visit the [Adobe Flash Player Debug Downloads](http://www.adobe.com/support/flashplayer/debug_downloads.html) page to download the **Flash Player projector content debugger** for your operating system.

## Instructions

1. Create a new ActionScript project targeting [Adobe Flash Player](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-Flash-Player).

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

	We'll be using the **Launch SWF** debug configuration in a moment.

1. [Run the build task](Build-an-ActionScript-project-in-Visual-Studio-Code) with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Ensure that the **Attach SWF** configuration is selected is the **Debug** sidebar, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure [*launch.json*](launch.json-fields-for-SWF-debugging) to build your project automatically when you ask it to start debugging.

If you set the `preLaunchTask` field in [*launch.json*](launch.json-fields-for-SWF-debugging) to the name of one of the [built-in tasks provided by the ActionScript & MXML extension](Tasks-for-ActionScript-and-MXML-in-Visual-Studio-Code), it will automatically run that task before debugging.

> You can find the complete list of tasks that are available in your workspace when you go to the **Terminal** menu and choose **Run Task...**.

For simple projects, the `preLaunchTask` field in [*launch.json*](launch.json-fields-for-SWF-debugging) should be set to **ActionScript: compile debug - asconfig.json**:

``` json5
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"preLaunchTask": {
		"type": "ActionScript",
		"command": "compile debug - asconfig.json"
	}
}
```

If your workspace contains multiple root folders, you may need include the name of the root folder before *asconfig.json* in the task name:
``` json5
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"preLaunchTask": {
		"type": "ActionScript",
		"command": "compile debug - MyProject/asconfig.json"
	}
}
```

> **Warning:** If you're compiling debug builds using the [*Quick Compile & Debug* command](Quicker-debugger-builds-for-ActionScript-projects-in-Visual-Studio-Code), **DO NOT** use `preLaunchTask`. It will cause your project to build twice before starting the debugger, which won't be very "quick" at all! 😄

## Launch in a specific version of standalone Adobe Flash Player

If possible, the standalone Adobe Flash Player will open automatically when you debug a SWF program. On Windows and macOS, the debugger will look for an application that is associated with the `.swf` file extension. On Linux, the debugger will attempt to find a `flashplayer` or `flashplayerdebugger` executable by searching the directories registered with the `$PATH` environment variable.

If the standalone Adobe Flash Player cannot be opened automatically — or if you prefer to test SWF content in a specific version of Adobe Flash Player — you may add the [`runtimeExecutable`](launch.json-fields-for-SWF-debugging#runtimeexecutable) field in [*launch.json*](launch.json-fields-for-SWF-debugging) to customize which application is launched.

On Windows, set [`runtimeExecutable`](launch.json-fields-for-SWF-debugging#runtimeexecutable) to the absolute path of the `.exe` file:

``` json
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"runtimeExecutable": "c:\\Downloads\\flashplayer_sa_debug.exe"
}
```

On macOS, set [`runtimeExecutable`](launch.json-fields-for-SWF-debugging#runtimeexecutable) to the absolute path of the `.app` file:

``` json
"runtimeExecutable": "/Applications/Flash Player.app"
```

On Linux, set [`runtimeExecutable`](launch.json-fields-for-SWF-debugging#runtimeexecutable) to the absolute path of the executable file:

``` json
"runtimeExecutable": "/home/Downloads/flashplayerdebugger"
```

## Further Reading

* [launch.json fields for SWF debugging](launch.json-fields-for-SWF-debugging)
* [Debugging in Visual Studio Code (visualstudio.com)](https://code.visualstudio.com/docs/editor/debugging)