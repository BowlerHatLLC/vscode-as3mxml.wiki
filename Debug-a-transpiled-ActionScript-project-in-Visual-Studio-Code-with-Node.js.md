1. [Create a new ActionScript project that targets Node.js.](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Node.js)

1. In your project's [*asconfig.json*](asconfig.json), specify the `source-map` compiler option.

	``` json
	"compilerOptions": {
		"source-map": true
	}
	```

	This will allow you to debug using the original _.as_ files instead of the generated _.js_ files.

1. In Visual Studio Code, open the **Debug** menu and select **Add Configuration…**.

1. It will ask you to select an environment. Select **Node.js**.

1. Modify the `program` field, and add the `cwd` and `outFiles` fields in the Node.js launch configuration.

	``` json
	{
		"type": "node",
		"request": "launch",
		"name": "Launch Program",
		"skipFiles": [
			"<node_internals>/**"
		],
		"program": "${workspaceFolder}/bin/js-debug/index.js",
		"cwd": "${workspaceRoot}/bin/js-debug",
		"outFiles": [
			"${workspaceRoot}/bin/js-debug/**/*.js"
		]
	}
	```

1. [Run the build task](Build-an-ActionScript-project-in-Visual-Studio-Code) with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Open Visual Studio Code's **Debug** menu, and select **Start Debugging**. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

## Build automatically before debugging

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure *launch.json* to build your project automatically when start debugging in Visual Studio Code. By setting the `preLaunchTask` field in *launch.json* to the name of one of your workspace's tasks, it will automatically run that task before the debugger is launched.

> **Warning:** If you're compiling debug builds using the [*Quick Compile & Debug* command](Quicker-debugger-builds-for-ActionScript-projects-in-Visual-Studio-Code), **DO NOT** use `preLaunchTask`. It will cause your project to build twice before starting the debugger, which won't be very "quick" at all! 😄

If you have a [default build task](Build-an-ActionScript-project-in-Visual-Studio-Code#set-the-default-build-task) configured, the `preLaunchTask` field in *launch.json* should contain the `${defaultBuildTask}` token:

``` json5
"preLaunchTask": "${defaultBuildTask}"
```

If you prefer, you can use the exact name of any of the [built-in tasks provided by the ActionScript & MXML extension](Tasks-for-ActionScript-and-MXML-in-Visual-Studio-Code):

``` json5
"preLaunchTask": "ActionScript: compile debug - asconfig.json"
```

> You can find the complete list of tasks that are available in your workspace when you go to the **Terminal** menu and choose **Run Task...**.

## Further Reading

* [Debugging in Visual Studio Code (visualstudio.com)](https://code.visualstudio.com/docs/editor/debugging)