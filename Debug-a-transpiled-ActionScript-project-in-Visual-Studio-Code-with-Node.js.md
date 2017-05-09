1. [Create a new ActionScript project that targets Node.js.](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Node.js)

1. In your project's [`asconfig.json`](asconfig.json), specify the `source-map` compiler option.

	``` json
	"compilerOptions": {
		"source-map": true,
	}
	```

	This will allow you to debug using the original ActionScript code.

1. [Create `tasks.json` to compile your project.](Create-tasks.json-to-compile-an-ActionScript-project)

1. Open the Visual Studio Code command palette by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS).

1. Type `launch` and select **Debug: Open launch.json**.

1. It will ask you to select an environment. Select **NextGenAS Node.js**.

1. Build the project by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Open Visual Studio Code's **Debug** pane, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure `launch.json` to build your project automatically before starting the debugger. If you set the `"preLaunchTask"` field in `launch.json` to the same value as the `"command"` field from `tasks.json`, it will automatically run that task before debugging.

In the following example, `tasks.json` runs `asconfigc`, so that's what we set as the `"preLaunchTask"`:

``` json
"preLaunchTask": "asconfigc"
```

Note: If the `"command"` field in `tasks.json` contains an absolute path to an executable, you must include the full path.

``` json
"preLaunchTask": "/path/to/asconfigc"
```

## Further Reading

* [Visual Studio Code: Debugging](https://code.visualstudio.com/docs/editor/debugging)