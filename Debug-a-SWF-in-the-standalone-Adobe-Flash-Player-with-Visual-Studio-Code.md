> 🚨 **Attention:** Adobe has discontinued development of Flash Player. For more details, see [Adobe Flash Player End Of Life](https://www.adobe.com/products/flashplayer/end-of-life.html). The document below is kept for educational purposes.

## Prerequisites

* [Install the Debugger for SWF extension for Visual Studio Code](Install-the-Debugger-for-SWF-extension-for-Visual-Studio-Code)

Additionally, before debugging a SWF file, you will need to download a special version of the Adobe Flash Player that supports debugging. Use the following URLs to download the **Flash Player projector content debugger** for your operating system.

- Windows: https://fpdownload.macromedia.com/pub/flashplayer/updaters/32/flashplayer_32_sa_debug.exe
- macOS: https://fpdownload.macromedia.com/pub/flashplayer/updaters/32/flashplayer_32_sa_debug.dmg
- Linux: https://fpdownload.macromedia.com/pub/flashplayer/updaters/32/flash_player_sa_linux_debug.x86_64.tar.gz

> Note: As of June 2026, these URLs were still active, but it is best to assume that they could be removed by Adobe at any time, without notice. If you anticipate needing a standalone Adobe Flash Player executable in the future, you should download and keep a backup copy somewhere safe. If these URLs are removed, you may need to find a way to run your SWF using [Adobe AIR from HARMAN](https://airsdk.harman.com/) instead.

## Debugging Instructions

1. Create a new ActionScript project targeting [Adobe Flash Player](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-Flash-Player).

1. In Visual Studio Code, open the **Run** menu and select **Add Configuration…**.

1. When prompted to **Select Environment**, choose **SWF**.

	-----

	If [*.vscode/launch.json*](launch.json-fields-for-SWF-debugging) already exists in your workspace, you will be given a list of snippets to choose from instead. Select either **SWF: Launch Standalone SWF**.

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

* [_launch.json_ fields for SWF debugging](launch.json-fields-for-SWF-debugging)
* [Debugging in Visual Studio Code (visualstudio.com)](https://code.visualstudio.com/docs/editor/debugging)