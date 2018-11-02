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

Instead of building manually with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, you can configure [*launch.json*](launch.json-fields-for-SWF-debugging) to build your project automatically when you ask it to start debugging.

If you set the `preLaunchTask` field in [*launch.json*](launch.json-fields-for-SWF-debugging) to the name of one of the [built-in tasks provided by the ActionScript & MXML extension](Tasks-for-ActionScript-and-MXML-in-Visual-Studio-Code), it will automatically run that task before debugging.

> You can find the complete list of tasks that are available in your workspace when you go to the **Terminal** menu and choose **Run Task...**.

For simple projects, the `preLaunchTask` field in [*launch.json*](launch.json-fields-for-SWF-debugging) should be set to **ActionScript: compile debug - asconfig.json**:

``` json5
"preLaunchTask": {
	"type": "ActionScript",
	"command": "compile debug - asconfig.json"
}
```

If your workspace contains multiple root folders, you may need include the name of the root folder before *asconfig.json* in the task name:
``` json5
"preLaunchTask": {
	"type": "ActionScript",
	"command": "compile debug - MyProject/asconfig.json"
}
```

> **Warning:** If you're compiling debug builds using the [*Quick Compile & Debug* command](Quicker-debugger-builds-for-ActionScript-projects-in-Visual-Studio-Code), **DO NOT** use `preLaunchTask`. It will cause your project to build twice before starting the debugger, which won't be very "quick" at all! 😄

## Further Reading

* [Debugging in Visual Studio Code (visualstudio.com)](https://code.visualstudio.com/docs/editor/debugging)