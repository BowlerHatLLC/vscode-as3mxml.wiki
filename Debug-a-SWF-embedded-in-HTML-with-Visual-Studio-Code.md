## Prerequisites

Before debugging a SWF file embedded in HTML, you will need to install a special version of the Adobe Flash Player plugin that supports debugging. Visit the [Adobe Flash Player Debug Downloads](http://www.adobe.com/support/flashplayer/debug_downloads.html) page to download this version of the plugin.

Please refer to the [Adobe Flash Player content debugger compatibility table](Adobe-Flash-Player-content-debugger-compatibility-table), if you are unsure which download is appropriate for your operating system and web browser.

## Instructions

1. Create a new ActionScript project targeting [Adobe Flash Player](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-Flash-Player).

1. In Visual Studio Code, open the command palette by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS).

1. Type `launch` and select **Debug: Open launch.json**.

1. When prompted to **Select Environment**, choose **SWF**.

	-----

	If *.vscode/launch.json* already exists in your workspace, you will not be asked to specify the environment. Instead, the existing file will open. You may click the **Add Configuration** button to add a new SWF debugging configuration to the existing file. Several default snippets are available, depending on which Adobe Flash runtime you are targeting.

	-----

1. A new editor will open with a *launch.json* file that looks something like this:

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

	The `program` field in *launch.json* should be populated automatically, based on the `output` compiler option or the main class name specified in [*asconfig.json*](asconfig.json). Modify this value to point to an HTML file that embeds this SWF instead. The new value might look something like this:

		"program": "bin/index.html"

1. [Run the build task](Build-an-ActionScript-project-in-Visual-Studio-Code) with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Open Visual Studio Code's **Debug** pane, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure *launch.json* to build your project automatically when you ask it to start debugging.

If you set the `preLaunchTask` field in *launch.json* to the same value as the `identifier` field of the [default build task from *tasks.json*](Build-an-ActionScript-project-in-Visual-Studio-Code#set-the-default-build-task), it will automatically run that task before debugging.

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

``` json
"preLaunchTask": "build-debug"
```

## Launch in a specific web browser

If possible, a web browser will open automatically when you debug a SWF embedded in HTML. On Windows and macOS, the debugger will open your default web browser if the Adobe Flash Player plugin is installed. On Linux, the debugger will attempt to open Firefox.

If your default web browser cannot be opened automatically — or if you prefer to test SWF content in a different web browser — you may add the `runtimeExecutable` field in *launch.json* to customize which application is launched.

On Windows, set `runtimeExecutable` to the absolute path of the browser's `.exe` file:

``` json
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"program": "bin/index.html",
	"runtimeExecutable": "c:\\Program Files (x86)\\Mozilla Firefox\\firefox.exe"
}
```

On macOS, set `runtimeExecutable` to the absolute path of the browser's `.app` file:

``` json
"runtimeExecutable": "/Applications/Firefox.app"
```

On Linux, set `runtimeExecutable` to the absolute path of the browser's executable file:

``` json
"runtimeExecutable": "/usr/bin/firefox"
```

## Further Reading

* [Visual Studio Code: Debugging](https://code.visualstudio.com/docs/editor/debugging)
* [Adobe Flash Player content debugger compatibility table](Adobe-Flash-Player-content-debugger-compatibility-table)