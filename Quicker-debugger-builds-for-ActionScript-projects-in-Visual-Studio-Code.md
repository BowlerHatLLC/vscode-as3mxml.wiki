The [ActionScript & MXML extension for Visual Studio Code](https://as3mxml.com/) includes a special **experimental** feature that enables quick debugger builds so that you can iterate faster during development. Visual Studio Code can keep the compiler in memory, so that it (and the Java Virtual Machine that it runs on) doesn't need to be reloaded each time that you want to build your project and start debugging. After the first build, each following build will be faster (taking up to half the time, in some cases!)

> **Note**: For release builds, you should always run the compiler using the [standard build tasks](Build-an-ActionScript-project-in-Visual-Studio-Code). This *quick compile* feature is meant for creating debugger builds only.

## Instructions

Open the command palette by going to the **View** menu and selecting **Command Palette...**.

> You may also use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS) to open the command palette

Run the **ActionScript: Quick Compile & Debug (Experimental)** command:

![Screenshot of the ActionScript: Quick Compile & Debug command in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/quick-compile-and-debug.png)

> You may also use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd> on macOS) to run the **ActionScript: Quick Compile & Debug (Experimental)** command without opening the command palette. If you're familiar with Adobe Animate (formerly known as Flash Professional), this keyboard shortcut is inspired by the shortcut for Animate's **Debug Movie** command.

When you run the command, a new **Output** panel named **ActionScript & MXML: Quick Compile** will open and the output from the compiler will be displayed:

![Screenshot of the Quick Compile & Debug output panel in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/quick-compile-and-debug-output.png)

If the build completes successfully, the debugger will be launched automatically.

## Troubleshooting

### My build runs twice before Visual Studio Code starts the debugger

Open *.vscode/launch.json* and remove or comment out the `preLaunchTask` field.