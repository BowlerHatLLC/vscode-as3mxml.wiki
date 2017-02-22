1. Create a new ActionScript project targeting [HTML and JavaScript (no framework)](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-JavaScript-and-HTML) or the [Apache FlexJS framework](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-FlexJS).

1. In your project's [`asconfig.json`](asconfig.json), specify the `source-map` compiler option.

	``` json
	"compilerOptions": {
		"source-map": true,
	}
	```

	This will allow you to debug using the original ActionScript code.

1. [Create `tasks.json` to compile your project.](Create-tasks.json-to-compile-an-ActionScript-project)

1. Install the [Debugger for Chrome extension](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) for Visual Studio Code.

1. Create a directory named `.vscode`, if it doesn't already exist.

1. In the `.vscode` directory, create a file named `launch.json`.

	* To load from a web server, add the following content to `launch.json`:

		``` json
		{
			"version": "0.2.0",
			"configurations": [
				{
					"name": "Launch Chrome against localhost, with sourcemaps",
					"type": "chrome",
					"request": "launch",
					"url": "http://localhost:8080",
					"sourceMaps": true,
					"webRoot": "${workspaceRoot}"
				}
			]
		}
		```

		Customize the `url` field to point to the correct URL for your web server.

	* To load a local HTML file, add the following content to `launch.json`:

		``` json
		{
			"version": "0.2.0",
			"configurations": [
				{
					"name": "Launch Chrome against debug.html, with sourcemaps",
					"type": "chrome",
					"request": "launch",
					"file": "${workspaceRoot}/debug.html",
					"sourceMaps": true
				}
			]
		}
		```

		If you are using the `html-template` compiler option with a nightly build of Apache FlexJS 0.8, you can set the `file` field to `${workspaceRoot}/bin/js-debug/index.html`.

1. Build the project by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

1. Open Visual Studio Code's **Debug** pane, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

	**Warning:** If Chrome is already running, be sure to exit completely before you start debugging. Visual Studio Code must start Chrome with special command line options that enable Chrome and the debugger to communicate.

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

## Common issues

### Error: Cannot connect to runtime process, timeout after 10000 ms

The Chrome debugging extension needs to launch Chrome with a special command line option. If Chrome is already open, you may get this error. You must quit Chrome before you start debugging. If Chrome is your primary web browser, consider debugging with [Firefox](./Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Mozilla-Firefox) instead.