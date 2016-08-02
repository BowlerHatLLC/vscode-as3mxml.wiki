1. [Create a new ActionScript project that targets JavaScript](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-JavaScript)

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
1. Build the project

1. In the Visual Studio Code **Debug** pane, press the button with the play icon to start debugging, or use the `F5` keyboard shortcut.