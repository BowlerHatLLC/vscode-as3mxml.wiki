-----

Debugging SWF files in the standalone Adobe Flash Player will be supported in the upcoming version 0.4.0 of the NextGen ActionScript extension. This version is still in development, and it has not yet been released yet.

-----

## Prerequisites

Before debugging a SWF file, you will need to download a special version of the Adobe Flash Player that supports debugging. Visit the [Adobe Flash Player Debug Downloads](http://www.adobe.com/support/flashplayer/debug_downloads.html) page to download the **Flash Player projector content debugger** for your operating system.

## Instructions

1. Create a new ActionScript project targeting [Adobe Flash Player](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-Flash-Player).

1. In your project's [`asconfig.json`](asconfig.json), be sure to add the `debug` compiler option.

	``` json
	"compilerOptions": {
		"debug": true,
	}
	```

	This will tell the compiler to create a SWF file that is compatible with the debugger.

1. [Create `tasks.json` to compile your project.](Create-tasks.json-to-compile-an-ActionScript-project)

1. In Visual Studio Code, open the command palette by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS).

1. Type `launch` and select **Debug: Open launch.json**.

1. When prompted to **Select Environment**, choose **SWF**.

	-----

	If `.vscode/launch.json` already exists in your workspace, you will not be asked to specify the environment. Instead, the existing file will open. You may click the **Add Configuration** button to add a new SWF debugging configuration to the existing file. Several default snippets are available, depending on which Adobe Flash runtime you are targeting.

	-----

1. A new editor will open with a `launch.json` file that looks something like this:

	```
	{
		// Use IntelliSense to learn about possible SWF debug attributes.
		// Hover to view descriptions of existing attributes.
		// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
		"version": "0.2.0",
		"configurations": [
			{
				"type": "swf",
				"request": "launch",
				"name": "Launch SWF",
				"program": "bin/MyProject.swf"
			}
		]
	}
	```

	The `program` field in `launch.json` should be populated automatically, based on the `output` compiler option or the name of the main class name specified in [`asconfig.json`](asconfig.json).

1. Build the project by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Open Visual Studio Code's **Debug** pane, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure `launch.json` to build your project automatically before debugging. If you set the `"preLaunchTask"` field in `launch.json` to the same value as the `"command"` field from `tasks.json`, it will automatically run that task before debugging.

In the following example, `tasks.json` runs `asconfigc`, so that's what we set as the `"preLaunchTask"`:

``` json
"preLaunchTask": "asconfigc"
```

Note: If the `"command"` field in `tasks.json` contains an absolute path to an executable, you must include the full path.

``` json
"preLaunchTask": "/path/to/asconfigc"
```

## Launch in a specific version of standalone Adobe Flash Player

If possible, the standalone Adobe Flash Player will open automatically when you debug a SWF program. On Windows and macOS, the debugger will look for an application that is associated with the `.swf` file extension. On Linux, the debugger will attempt to find a `flashplayer` or `flashplayerdebugger` executable by searching the directories registered with the `$PATH` environment variable.

If the standalone Adobe Flash Player cannot be opened automatically — or if you prefer to test SWF content in a specific version of Adobe Flash Player — you may add the `runtimeExecutable` field in `launch.json` to customize which application is launched.

On Windows, set `runtimeExecutable` to the absolute path of the `.exe` file:

``` json
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"program": "bin/MyProject.swf",
	"runtimeExecutable": "c:\\Downloads\\flashplayer_sa_debug.exe"
}
```

On macOS, set `runtimeExecutable` to the absolute path of the `.app` file:

``` json
"runtimeExecutable": "/Applications/Flash Player.app"
```

On Linux, set `runtimeExecutable` to the absolute path of the executable file:

``` json
"runtimeExecutable": "/home/Downloads/flashplayerdebugger"
```