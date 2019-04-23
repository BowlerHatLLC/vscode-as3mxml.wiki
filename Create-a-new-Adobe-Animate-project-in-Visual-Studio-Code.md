Learn to set up an ActionScript 3.0 project in Visual Studio Code that integrates with [Adobe Animate](https://www.adobe.com/products/animate.html).

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project. This is where you'll save your *.fla* file, all of your *.as* files, and anything that you need for this specific project.

1. Create a new **ActionScript 3.0** project in Adobe Animate, and save the *.fla* file into your project directory.

1. Open the project directory in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Choose an ActionScript SDK for your workspace.](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code). The [Adobe AIR SDK & Compiler](https://www.adobe.com/devnet/air/air-sdk-download.html) is recommended. This SDK will not be used to compile your project, but it is necessary to provide code intelligence inside Visual Studio Code.

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"animateOptions": {
			"file": "MyApp.fla"
		},
		"files":
		[
			"Main.as"
		]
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


1. Inside Adobe Animate, go to **File** -> **ActionScript Settings...**.

1. Set the **Document Class** to `Main`.

## Run and Debug

Inside Visual Studio Code, you may activate **Test Movie** using the same <kbd>Ctrl</kbd>+<kbd>Enter</kbd> keyboard shortcut as Adobe Animate. Inside Animate, if you are prompted to run or open a *.jsfl* file, choose **Run as command**.

Similarly, you may use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd> keyboard shortcut in Visual Studio code to run the **Debug Movie** command in Adobe Animate.

## Compile and Publish

The extension integrates with [Visual Studio Code's task system](https://code.visualstudio.com/docs/editor/tasks) to provide a number of tasks to build your project with Adobe Animate.

Go to the **Terminal** menu and select **Run Build Task...**

> Alternatively, use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

A list of available tasks for Adobe Animate projects will appear:

![Screenshot of compile tasks for ActionScript in Visual Studio Code](https://bowlerhatllc.github.io/vscode-as3mxml/img/task-provider-adobe-animate.png)

> If you don't see these tasks, you may have forgotten to create an [*asconfig.json*](asconfig.json) file for your project, or the [`animateOptions`](asconfig.json#adobe-animate-options) section may be missing. Alternatively, you may have accidentally saved the *asconfig.json* file in the wrong directory.

The **compile** tasks will create your project's *.swf* file only.

The **publish** tasks will build your entire project, which may include packaging an app for Adobe AIR or creating an HTML wrapper for embedding Adobe Flash Player content on the web.

When you select a task, Visual Studio Code will pass control to Adobe Animate to either compile the SWF file or do a complete publish.

## Troubleshooting

### What should I do if I see a dialog with the title "Open JSFL File" that asks if I want to "Run as command" or "Open to edit"?

Choose **Run as command**. Visual Studio Code is attempting to use a *.jsfl* script file to control Adobe Animate. To skip this dialog in the future, choose **Run as command** and check the **Don't show again** check box.