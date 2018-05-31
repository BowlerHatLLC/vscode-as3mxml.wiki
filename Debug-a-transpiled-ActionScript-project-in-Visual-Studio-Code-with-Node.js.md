1. [Create a new ActionScript project that targets Node.js.](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Node.js)

1. In your project's [*asconfig.json*](asconfig.json), specify the `source-map` compiler option.

	``` json
	"compilerOptions": {
		"source-map": true,
	}
	```

	This will allow you to debug using the original ActionScript code.

1. In Visual Studio Code, open the **View** menu and select **Debug**. Alternatively, click the debug icon on the sidebar, or use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> on macOS).

1. Click the gear ⚙︎ icon to configure the launch configurations for your workspace.

1. It will ask you to select an environment. Select **NextGenAS Node.js**.

1. [Run the build task](Build-an-ActionScript-project-in-Visual-Studio-Code) with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Open Visual Studio Code's **Debug** pane, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure `launch.json` to build your project automatically when you ask it to start debugging.

If you set the `preLaunchTask` field in `launch.json` to the same value as the `identifier` field of the [default build task from `tasks.json`](Build-an-ActionScript-project-in-Visual-Studio-Code#set-the-default-build-task), it will automatically run that task before debugging.

> **Warning:** If you're compiling debug builds using the [*Quick Compile & Debug* command](Quicker-debugger-builds-for-ActionScript-projects-in-Visual-Studio-Code), **DO NOT** use `preLaunchTask`. It will cause your project to build twice before starting the debugger, which won't be very "quick" at all! 😄

In the following `tasks.json`, the default build task has a `"build-debug"` identifier:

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

Specify that identifier as the `preLaunchTask` in `launch.json` to run that task automatically when launching in the debugger:

``` json
"preLaunchTask": "build-debug"
```

## Further Reading

* [Debugging in Visual Studio Code (visualstudio.com)](https://code.visualstudio.com/docs/editor/debugging)