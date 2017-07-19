1. [Create a new ActionScript project that targets Node.js.](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Node.js)

1. In your project's [`asconfig.json`](asconfig.json), specify the `source-map` compiler option.

	``` json
	"compilerOptions": {
		"source-map": true,
	}
	```

	This will allow you to debug using the original ActionScript code.

1. Open the Visual Studio Code command palette by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS).

1. Type `launch` and select **Debug: Open launch.json**.

1. It will ask you to select an environment. Select **NextGenAS Node.js**.

1. [Run the build task](Build-an-ActionScript-project-in-Visual-Studio-Code) with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Open Visual Studio Code's **Debug** pane, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure `launch.json` to build your project automatically when you ask it to start debugging.

If you set the `preLaunchTask` field in `launch.json` to the same value as the `identifier` field of the [default build task from `tasks.json`](Build-an-ActionScript-project-in-Visual-Studio-Code#set-the-default-build-task), it will automatically run that task before debugging.

In the following example, the the task with the `"build-debug"` identifier is run before launching in the debugger:

``` json
"preLaunchTask": "build-debug"
```

## Further Reading

* [Visual Studio Code: Debugging](https://code.visualstudio.com/docs/editor/debugging)