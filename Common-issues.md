## NextGen ActionScript extension exited with error code 1

This error may indicate that files are missing or damaged in the Apache FlexJS SDK. It may help to reinstall Apache FlexJS.

## Rename class or interface does not work

Currently, while Visual Studio Code can rename a symbol, the extension API does not expose a way to rename a file at the same time. Once this is available, the extension will be updated to support renaming types. There is no workaround, except to do the modifications manually. To follow progress, see [issue #3](https://github.com/BowlerHatLLC/vscode-nextgenas/issues/3).

## Debugger will not stop at breakpoints on startup

If you're launching your Apache FlexJS app in a web browser, such as Chrome or Firefox, the debugger may not stop at certain breakpoints when the page first loads.

As a workaround, add a [`debugger`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/debugger) statement before the main class is instantiated in your HTML file:

``` html
<script>
	debugger;
	new MainClass();
</script>
```

The debugger will automatically pause at this line. Press the green continue button in the debugger controls, or use the `F5` keyboard shortcut, to resume debugging and access the breakpoints that previously didn't work.

Note: The `debugger` statement cannot be used in ActionScript. It must be added in the JavaScript on the HTML page.