Learn to set up an ActionScript 3.0 project in [Visual Studio Code](https://code.visualstudio.com/) that integrates with [Adobe Animate](https://www.adobe.com/products/animate.html).

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project. This is where you'll save your *.fla* file, all of your *.as* files, and anything that you need for this specific project.

1. Create a new **ActionScript 3.0** project in Adobe Animate, and save the *.fla* file into your project directory.

1. Open the project directory in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Choose an ActionScript SDK for your workspace.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) The [Adobe AIR SDK & Compiler](https://www.adobe.com/devnet/air/air-sdk-download.html) is recommended. This SDK will not be used to compile your project, but it is necessary to provide code intelligence inside Visual Studio Code.

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"animateOptions": {
			"file": "MyApp.fla"
		},
		"compilerOptions": {
			"source-path": [
				"src"
			]
		},
		"mainClass": "Main"
	}
	```

	Replace *MyApp.fla* with the name of your *.fla* file.

1. Create a file named *Main.as* and save it in the same directory as your *.fla* file. Add the following code:

	``` actionscript
	package
	{
		import flash.display.MovieClip;

		public class Main extends MovieClip
		{
			public function Main()
			{
			}
		}
	}
	```


1. Inside Adobe Animate, go to **File** → **ActionScript Settings...**.

1. Set the **Document Class** to `Main` to match the name of the class that we just created.

## Compile and Publish

The extension integrates with [Visual Studio Code's task system](https://code.visualstudio.com/docs/editor/tasks) to provide a number of tasks to build your project with Adobe Animate.

Go to the **Terminal** menu and select **Run Build Task...**

> Alternatively, use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

A list of available tasks for Adobe Animate projects will appear:

![Screenshot of compile tasks for ActionScript in Visual Studio Code](https://bowlerhatllc.github.io/vscode-as3mxml/img/task-provider-adobe-animate.png)

> If you don't see these tasks, you may have forgotten to create an [*asconfig.json*](asconfig.json) file for your project, or the [`animateOptions`](asconfig.json#adobe-animate-options) section may be missing. Alternatively, you may have accidentally saved the *asconfig.json* file in the wrong directory.

The **compile** tasks will create your project's *.swf* file only.

The **publish** tasks will build your entire project, which may include packaging an app for Adobe AIR or creating an HTML wrapper for embedding Adobe Flash Player content on the web.

When you select a task, Visual Studio Code will pass control to Adobe Animate to complete the task.

## Run and Debug

You have the choice to run or debug your project using either Adobe Animate or the SWF debugger in Visual Studio Code.

### Test/Debug Movie in Adobe Animate

Visual Studio Code includes some keyboard shortcuts that should be familiar to Adobe Animate users. When triggered, control will be passed from Visual Studio Code to Adobe Animate to run the commands.

To activate the **Test Movie** command, use the <kbd>Ctrl</kbd>+<kbd>Enter</kbd> (or <kbd>Command</kbd>+<kbd>Enter</kbd> on macOS) keyboard shortcut in Visual Studio Code — just like you would in Adobe Animate. If Animate is not open yet, it will launch automatically, and your *.fla* file will be opened.

> If Adobe Animate prompts you either run a *.jsfl* file or edit it, choose **Run as command**.

Similarly, you may use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd> (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd> on macOS) keyboard shortcut in Visual Studio Code to run the **Debug Movie** command in Adobe Animate.

### Debugging in Visual Studio Code

If you prefer, you may compile your *.swf* file with Adobe Animate, but use the SWF debugger in Visual Studio Code instead. This can be useful for [simulating devices with Adobe AIR](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/launch.json-configuration-settings-for-simulating-common-mobile-devices-in-Adobe-AIR), which is somewhat limited in Adobe Animate.

Before debugging, you will need to run the **Adobe Animate: compile debug** task to create your *.swf* file. See the [Compile and Publish](#compile-and-publish) above.

Next, take a look at the following documentation for debugging in various environments:

* [Debug an Adobe AIR mobile application in the simulator](Debug-an-Adobe-AIR-mobile-application-with-Visual-Studio-Code)
* [Debug an Adobe AIR mobile application on an iOS or Android device](Debug-an-Adobe-AIR-application-running-on-a-mobile-device-with-Visual-Studio-Code)
* [Debug an Adobe AIR desktop application](Debug-an-Adobe-AIR-desktop-application-with-Visual-Studio-Code)
* [Debug a SWF in the standalone Adobe Flash Player](Debug-a-SWF-in-the-standalone-Adobe-Flash-Player-with-Visual-Studio-Code)
* [Debug a SWF embedded in HTML](Debug-a-SWF-embedded-in-HTML-with-Visual-Studio-Code)

## Troubleshooting

### What should I do if I see a dialog with the title "Open JSFL File" that asks if I want to "Run as command" or "Open to edit"?

Choose **Run as command**. Visual Studio Code is attempting to use a *.jsfl* script file to control Adobe Animate. To skip this dialog in the future, choose **Run as command** and check the **Don't show again** check box.

### If I add a breakpoint in a timeline script, the SWF debugger in Visual Studio Code does not stop

Timeline scripts cannot be seen by Visual Studio Code, so breakpoints that you add in Adobe Animate will not be found. You may only add breakpoints to *.as* files in Visual Studio Code, or you must use the **Debug Movie** command in Adobe Animate.