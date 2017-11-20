The [ActionScript & MXML extension for Visual Studio Code](https://nextgenactionscript.com/vscode/) supports a variety of SDKs, including the Adobe AIR SDK & Compiler, the classic Apache Flex or Adobe Flex SDKs, Apache FlexJS, and the Feathers SDK.

> To choose an SDK, you must open a folder in Visual Studio Code to use it as your project's workspace. To open a folder, go to the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** view.

## The workspace's current SDK

Your workspace's currently selected SDK is displayed on the right side of the status bar at the bottom of the window.

![Screenshot of Visual Studio Code status bar with the FlexJS SDK selected](https://bowlerhatllc.github.io/vscode-nextgenas/img/sdk-picker-status-bar.png)

The item in the status bar may display *No SDK* if you haven't selected an SDK for your workspace, and if no other SDKs were discovered automatically.

## Choose a different SDK

The extension provides a helpful SDK picker that you can open by running the **ActionScript: Select Workspace SDK** command.

Open the command palette by going to the **View** menu and selecting **Command Palette...**.

> You may also use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS) to open the command palette

Run the **ActionScript: Select Workspace SDK** command. Simply start typing its name to filter the list of available commands.

![Screenshot of the ActionScript: Select Workspace SDK command in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/select-workspace-sdk-command.png)

> Alternatively, if the currently selected SDK is displayed in the status bar, you can click its name to open the SDK picker and choose a different SDK.

A list of available SDKs will be displayed:

![Screenshot of the ActionScript SDK Picker in Visual Studio Code that displays a list of available SDKs](https://bowlerhatllc.github.io/vscode-nextgenas/img/sdk-picker.png)

When you choose one of the SDKs from this list, it will update the [`nextgenas.sdk.framework`](./Extension-settings#nextgenassdkframework) setting in your current workspace. The extension will load the framework from the selected SDK to provide API completion and other code intelligence features for that particular SDK.

## Add more SDKs to the list

The first time that you open the SDK picker, you may see several SDKs populated automatically from known locations (such as the SDKs installed with Adobe Flash Builder or defined on your `PATH` or `FLEX_HOME` environment variables). You should also see an option that says **Add more SDKs to this list...**. You can select this option to open Visual Studio Code's settings. Pass the absolute path of a directory containing one or more downloaded SDKs to the [`nextgenas.sdk.searchPaths`](./Extension-settings#nextgenassdksearchpaths) setting:

``` json
{
	"nextgenas.sdk.searchPaths": "/path/to/downloaded/sdks"
}
```

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)