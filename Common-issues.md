## "Unknown argument: air" error

If you see this error when trying to [package an Adobe AIR application](Package-an-Adobe-AIR-application-in-Visual-Studio-Code), please update [**asconfigc** from npm](https://www.npmjs.com/package/asconfigc) to version 0.6.0 or newer.

## "Unknown argument: sdk" error

If you see this error when trying to [build an ActionScript project](Build-an-ActionScript-project-in-Visual-Studio-Code), please update [**asconfigc** from npm](https://www.npmjs.com/package/asconfigc) to version 0.6.0 or newer.

## "Unknown compiler option" error

Sometimes, when trying to use a compiler option in the [`compilerOptions`](https://github.com/BowlerHatLLC/vscode-nextgenas/wiki/asconfig.json#compileroptions) field of *asconfig.json*, a build will fail with an "Unknown compiler option" error. This could happen when trying to use new compiler options (or even advanced ones that are less commonly used).

As a workaround, try to add the option to the [`additionalOptions`](https://github.com/BowlerHatLLC/vscode-nextgenas/wiki/asconfig.json#additionaloptions) string instead. Then, [create a new issue](https://github.com/BowlerHatLLC/vscode-nextgenas/issues) for the missing compiler option so that it can be added in a future version.

## "Error: The actionscript task detection didn't contribute a task for the following configuration" error

This error may be displayed by Visual Studio Code for one of the following reasons:

* The current workspace may not have an ActionScript SDK configured, or the currently selected SDK is invalid. [Choose a different ActionScript SDK for the current workspace](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code).

* The chosen task may be misconfigured in your workspace's *tasks.json* file. Learn how to [build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code).

## The AIR Debug Launcher crashes immediately on startup

Check that the XML namespace in your AIR application descriptor matches the SDK version you are using to compile the SWF. For example, if you are using AIR SDK & Compiler 27 to compile your project, the XML namespace should be `http://ns.adobe.com/air/application/27.0`.

## Debugger will not stop at breakpoints on startup with Apache Royale

If you're launching your Apache Royale (or FlexJS) app in a web browser, such as Chrome or Firefox, the debugger may not stop at certain breakpoints when the page first loads.

As a workaround, add a [`debugger`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/debugger) statement before the main class is instantiated in your HTML file:

``` html
<script>
	debugger;
	new MainClass();
</script>
```

The debugger will automatically pause at this line. Press the green continue button in the debugger controls, or use the `F5` keyboard shortcut, to resume debugging and access the breakpoints that previously didn't work.

Note: The `debugger` statement cannot be used in ActionScript. It must be added in the JavaScript on the HTML page.