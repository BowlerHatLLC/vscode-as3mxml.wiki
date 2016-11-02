## Completing a class or interface with IntelliSense does not add an import

Click inside the name of the type that is highlighted in red. Press `Ctrl + .` (`Cmd + .` on Mac) and a menu will pop up with a command to import the type.

**This is a temporary workaround.** Until recently, adding an import was impossible using the extension APIs in Visual Studio Code. In version 1.5, Microsoft added support for multiple text edits in a completion item. This change has not yet been formalized in the [Language Server Protocol](https://github.com/Microsoft/language-server-protocol/), so it hasn't been exposed in the [typefox/ls-api](https://github.com/typefox/ls-api) Java library that we use either. Once it's available, the extension will be updated to automatically insert imports. To follow progress, see [issue #4](https://github.com/BowlerHatLLC/vscode-nextgenas/issues/4).

## NextGen ActionScript extension exited with error code 1

This may indicate that the version of Java installed on your computer needs to be upgraded. The NextGen ActionScript extension requires Java 8.

It may also indicate that files are missing or damaged in the Apache FlexJS SDK. Reinstalling Apache FlexJS may help.

## Rename class or interface does not work

Currently, while Visual Studio Code can rename a symbol, the extension API does not expose a way to rename a file at the same time. Once this is available, the extension will be updated to support renaming types. There is no workaround, except to do the modifications manually. To follow progress, see [issue #3](https://github.com/BowlerHatLLC/vscode-nextgenas/issues/3).

## Debugger will not stop at breakpoints on startup

If you're launching your app in a web browser, such as Chrome or Firefox, the debugger may not stop at certain breakpoints when the page first loads.

As a workaround, add a [`debugger`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/debugger) statement before the main class is instantiated in your HTML file:

``` html
<script>
	debugger;
	new MainClass();
</script>
```

The debugger to pause at this line. Press the green continue button in the debugger controls, or use the `F5` keyboard shortcut, to resume debugging and access the breakpoints that previously didn't work.

Note: The `debugger` statement cannot be used in ActionScript. It must be added in the JavaScript on the HTML page.