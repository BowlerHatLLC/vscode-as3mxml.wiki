1. Install the [`asconfigc`](https://www.npmjs.com/package/asconfigc) utility using `npm`. This requires [Node.js](https://nodejs.org/).

	`npm install -g asconfigc`

1. In Visual Studio Code, open the command palette by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS).

1. Type `tasks` and select **Tasks: Configure Task Runner (ActionScript - asconfig.json)**.

1. The following document will open in your editor:

	``` js
	{
		// See https://go.microsoft.com/fwlink/?LinkId=733558
		// for the documentation about the tasks.json format
		"version": "0.1.0",
		"command": "asconfigc",
		"isShellCommand": true,
		"args": [
			"--debug=true"
			//"--flexHome=path/to/sdk"
		],
		"showOutput": "always"
	}
	```

1. While `asconfigc` will attempt to detect an appropriate SDK automatically, you can also uncomment the `--flexHome` argument and supply the path to a specific SDK, if you prefer.

	If transpiling to JavaScript, this path must point to an Apache FlexJS SDK. If building a SWF, other SDKs are supported. For instance, you may prefer to use the [Adobe AIR SDK & Compiler](http://www.adobe.com/go/air_sdk) or the [Feathers SDK](https://feathersui.com/sdk/).

1. To build your project, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS). `asconfigc` will automatically load your project's [`asconfig.json`](asconfig.json) file to determine which compiler arguments to use.

## Further Reading

* [Visual Studio Code: Integrate with External Tools via Tasks](https://code.visualstudio.com/docs/editor/tasks)