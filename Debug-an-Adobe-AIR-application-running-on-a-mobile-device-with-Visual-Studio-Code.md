1. Create a new ActionScript project targeting [Adobe AIR for mobile](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms).

1. In Visual Studio Code, open the **View** menu and select **Debug**. Alternatively, click the debug icon on the sidebar, or use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> on macOS).

1. Click the gear ⚙︎ icon to configure the launch configurations for your workspace.

1. When prompted to **Select Environment**, choose **SWF**.

	-----

	If [*.vscode/launch.json*](launch.json-fields-for-SWF-debugging) already exists in your workspace, you will not be asked to specify the environment. Instead, the existing file will open. You may click the **Add Configuration** button to add a new SWF debugging configuration to the existing file. Several default snippets are available, depending on which Adobe Flash runtime you are targeting.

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
			},
			{
				"type": "swf",
				"request": "attach",
				"name": "Attach SWF"
			}
		]
	}
	```

1. To debug on a mobile device, we'll need to add a couple of new launch configurations to this file.

	``` json5
	{
		"type": "swf",
		"request": "attach",
		"name": "Install and Attach (iOS)",
		"platform: "ios"
	},
	{
		"type": "swf",
		"request": "attach",
		"name": "Install and Attach (Android)",
		"platform: "android"
	}
	```

1. [Package the Adobe AIR application](Package-an-Adobe-AIR-application-in-Visual-Studio-Code). It must be a debug build for either iOS or Android.

1. Ensure that one of the new **Install and Attach** configurations is selected is the **Debug** sidebar, and press the button with the play ▶️ icon to start debugging. Alternatively, use the <kbd>F5</kbd> keyboard shortcut to start debugging.

1. When your app is finished installing, it will launch automatically on Android and connect to the debugger over wifi. On iOS, you will need to manually launch your application before the debugger will connect.

## Further Reading

* [launch.json fields for SWF debugging](launch.json-fields-for-SWF-debugging)
* [Visual Studio Code: Debugging](https://code.visualstudio.com/docs/editor/debugging)
* [Adobe: Installing AIR and AIR applications on mobile devices](https://help.adobe.com/en_US/air/build/WSfffb011ac560372f-5d0f4f25128cc9cd0cb-7ff6.html)
* [Adobe: ADT installApp command](https://help.adobe.com/en_US/air/build/WSfffb011ac560372f-5d0f4f25128cc9cd0cb-7ff6.html)
* [Adobe: ADT launchApp command](https://help.adobe.com/en_US/air/build/WS901d38e593cd1bac1e63e3d128fc240122-7ff8.html)