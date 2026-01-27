The [ActionScript & MXML extension for Visual Studio Code](https://as3mxml.com/) supports a variety of SDKs, including:

* [Adobe AIR SDK & Compiler](https://airsdk.harman.com/)
* [Apache Royale](https://royale.apache.org/)
* [Apache Flex](https://flex.apache.org/)
* [Adobe Flex](https://gist.github.com/joshtynjala/4f0f702ce23dd741ce21dafd9faf8ee8) 
* [Feathers SDK](https://feathersui.com/sdk/)

Before selecting an SDK that you downloaded from one of the sources above, you must open a folder in Visual Studio Code to use as your project's workspace. To open a folder, go to the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** view.

## The workspace's current SDK

Your workspace's currently selected SDK is displayed on the right side of the status bar at the bottom of the window, if you have a _.as_, _.mxml_, or _asconfig.json_ file open.

![Screenshot of Visual Studio Code status bar with an Adobe AIR SDK selected](https://bowlerhatllc.github.io/vscode-as3mxml/img/sdk-picker-status-bar.png)

The item in the status bar may display *No SDK* if you haven't selected an SDK for your workspace, and if the SDK discovery mechanism could not find any SDKs for you automatically.

![Screenshot of Visual Studio Code status bar with no SDK selected](https://bowlerhatllc.github.io/vscode-as3mxml/img/sdk-picker-status-bar-no-sdk.png)

## Choose a different SDK

Open the command palette by going to the **View** menu and selecting **Command Palette...**.

> You may also use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS) to open the command palette

Run the **ActionScript: Select Workspace SDK** command:

![Screenshot of the ActionScript: Select Workspace SDK command in Visual Studio Code](https://bowlerhatllc.github.io/vscode-as3mxml/img/select-workspace-sdk-command.png)

A list of available SDKs will be displayed (you may not necessarily see the exact same SDKs listed on your computer, of course):

![Screenshot of the ActionScript SDK Picker in Visual Studio Code that displays a list of available SDKs](https://bowlerhatllc.github.io/vscode-as3mxml/img/sdk-picker.png)

When you choose one of the SDKs from this list, it will update the [`as3mxml.sdk.framework`](./Extension-settings#as3mxmlsdkframework) setting in your current workspace. The extension will load the framework from the selected SDK to provide API completion and other code intelligence features for that particular SDK.

> **Tip:** You can also select the workspace SDK by clicking the name of the current SDK in the status bar, if it is currently displayed.

## Add more SDKs to the list

The first time that you open the SDK picker, you may see several SDKs populated automatically from known locations (such as the SDKs installed with Adobe Flash Builder or defined on your `PATH`, `ROYALE_HOME`, or `FLEX_HOME` environment variables). You should also see an option that says **Add more SDKs to this list...**. You can select this option to activate an dialog that allows you to select any folder from your computer that contains one or more SDKs.

Alternatively, you may open Visual Studio Code's settings and modify the [`as3mxml.sdk.searchPaths`](./Extension-settings#as3mxmlsdksearchpaths) setting manually:

``` json
{
	"as3mxml.sdk.searchPaths": [
		"/path/to/downloaded/sdks"
	]
}
```

## Next Steps

* [Create a new ActionScript project in Visual Studio Code](Create-a-new-ActionScript-project-in-Visual-Studio-Code)
* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Package an Adobe AIR application in Visual Studio Code](Package-an-Adobe-AIR-application-in-Visual-Studio-Code)

## Further Reading

* [How to install the Apache Flex SDK with Adobe AIR from HARMAN](https://joshblog.net/2024/how-to-install-apache-flex-with-adobe-air-from-harman/)