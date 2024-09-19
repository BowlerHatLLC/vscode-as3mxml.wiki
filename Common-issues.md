* [Installation Issues](#installation-issues)
* [Build Issues](#build-issues)
* [Debugging Issues](#debugging-issues)

## Installation Issues

### Adobe Flash Builder requires version 1.6 of the Java runtime, but the ActionScript & MXML extension requires Java 1.8 or newer. How can I use both at the same time?

You can safely install multiple versions of Java side by side. If you make Java 1.8 or newer the primary version of Java on your system, the ActionScript & MXML extension will find it automatically. If you prefer to make Java 1.6 the primary version, for some reason, you can use the [`as3mxml.java.path`](Extension-settings#as3mxmljavapath) setting for the ActionScript & MXML extension to manually specify the path to Java 1.8 or newer.

See also: [Adobe: Running Adobe Flash Builder on Win and Mac with Java 7/8](http://blogs.adobe.com/flashplayer/2018/02/running-adobe-flash-builder-on-mac-with-java-78.html)

## Build Issues

### "Unknown compiler option" error

Sometimes, when trying to use a compiler option in the [`compilerOptions`](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/asconfig.json#compileroptions) field of *asconfig.json*, a build will fail with an "Unknown compiler option" error. This could happen if you try to use a new compiler options that the extension doesn't know about (sometimes, even advanced options that are less commonly used may result in this error).

As a workaround, try to add the option to the [`additionalOptions`](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/asconfig.json#additionaloptions) string instead. Then, [create a new issue](https://github.com/BowlerHatLLC/vscode-as3mxml/issues) for the missing compiler option so that it can be added in a future version.

### "Error: The actionscript task detection didn't contribute a task for the following configuration" error

This error may be displayed by Visual Studio Code for one of the following reasons:

* The current workspace may not have an ActionScript SDK configured, or the currently selected SDK is invalid. [Choose a different ActionScript SDK for the current workspace](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code).

* The chosen task may be misconfigured in your workspace's *tasks.json* file. Learn how to [build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code).

* The location where you saved [*asconfig.json*](asconfig.json) may be incorrect. This file should be saved in the root directory of your project. Check if you've accidentally placed it in *.vscode/* or another incorrect sub-directory.

### "Invalid version specified: '9.0.124'." compiler error

You may receive this error if the default [`target-player`](asconfig.json#target-player) value in your workspace SDK is targeting a runtime that is older than Adobe Flash Player version 10.1. For example, this error may be reported when you select Adobe Flex 3.6 or older as your workspace SDK.

To use an older SDK that was released before Flash Player 10.1, you can fix this issue by specifying the [`target-player`](asconfig.json#target-player) compiler option with the value `10.1` or newer.

``` json
{
	"compilerOptions": {
		"target-player": "10.1"
	}
}
```

Additionally, your SDK must contain a *playerglobal.swc* file in the appropriate folder in the SDK for the specified `target-player` value. For version 10.1, it should be *frameworks/libs/player/10/playerglobal.swc*. Use a different version value for the directory name, as appropriate.

### "Error: Unable to resolve root class of SWF" when class is in a package

This error can happen when your main/root class is inside a package instead of at the top-level. You have two options for fixing this error:

1. As a workaround, move the main class to the top-level package. In other words, use `package {}` instead of `package com.example {}`.

2. Add your project's source directory to the [`source-path`](asconfig.json#source-path) compiler option. So, if your class is in *src/com/example/Main.as*, add *src* to the `source-path`.

### "Error: null" followed by build failure with error code 1

This error can happen sometimes when using JDK version 8. Try updating to a newer JDK, such as version 11 or version 17.

## Debugging Issues

### "Process terminated without establishing connection to debugger. error while loading initial content" error when launching an AIR application

Check that the XML namespace in your AIR application descriptor matches the version of your Adobe AIR SDK. For example, if you are using AIR SDK 27, the XML namespace should be `http://ns.adobe.com/air/application/27.0`. This error occurs when this XML namespace refers to an older version of Adobe AIR, but the SWF file is compiled with the [`swf-version`](asconfig.json#swf-version) set too high for that older version.

Alternatively, if you need to target an older version of Adobe AIR, but you need to compile with a newer SDK, set the [`swf-version` compiler option](asconfig.json#swf-version) to the appropriate value for the older version of AIR that you are targeting.

### "Process terminated without establishing connection to debugger. initial content not found" error when launching an AIR application

You may have set the [`application`](asconfig.json#application) field in [*asconfig.json*](asconfig.json) incorrectly. It should point to a file in your workspace that does not overlap with the output folder.

Additionally, double-check that the `<initialWindow>` section includes a `<content>` element. The extension will automatically populate this element when it copies your Adobe AIR application descriptor to the output folder. It may fail if the element is missing.

### "Process terminated without establishing connection to debugger. application descriptor not found" error when launching an AIR application

There are a few things that you can try to resolve this issue:

* Ensure that your Adobe AIR application descriptor was correctly copied to the output directory when you compiled your project. If it is be missing, something may be misconfigured in [*asconfig.json*](asconfig.json)
* Check that the contents of the Adobe AIR application descriptor are valid and do not contain any typos. For example, you may encounter this error when this file contains invalid XML (even if the file actually exists).

### "Error launching SWF debug session. Runtime not found for program" message displayed when attempting to launch a SWF in Adobe Flash Player

Download the **Adobe Flash Player projector content debugger** for your platform from [Adobe Flash Player Debug Downloads](https://www.adobe.com/support/flashplayer/debug_downloads.html), and make it the default program that opens *.swf* files.

If you prefer not to set the default program for *.swf* files, you may use the `runtimeExecutable` field in your project's *launch.json* file. Set `runtimeExecutable` to the path of the Adobe Flash Player projector content debugger.

``` json
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"runtimeExecutable": "c:\\Downloads\\flashplayer_sa_debug.exe"
}
```

On Windows, set it to the path to the _.exe_ file. On macOS, set it to the path of the _.app_ file.

### "Device uninstall failed for platform <platform> and application ID <id> with status code 15." error when debugging and Adobe AIR application on a device

The [Adobe AIR: ADT error messages](https://help.adobe.com/en_US/air/build/WSBE9908A0-8E3A-4329-8ABD-12F2A19AB5E9.html) documentation describes status code 15 like htis:

> No devices | Verify that a device is attached and turned on or that an emulator is running.

This error means that your Android or iOS device cannot be found. There are a few things that you can try.

1. Ensure that your Android or iOS device is connected to your computer with a USB cable.
2. Enable development mode on your device, if it is not already enabled.
3. If your device is on the lock screen, try unlocking it.
4. Check if your device is asking for permission to connect to your computer.
5. Disconnect the USB cable from your device and your computer, and try to reconnect them.

### Debugger will not stop at breakpoints on startup with Apache Royale

If you're launching your [Apache Royale](https://royale.apache.org/) app in Firefox, the debugger may not stop at certain breakpoints when your app first loads. However, you will find that breakpoints that are triggered later (such as those added inside mouse event listeners) work correctly.

This is a limitation of the Firefox debug protocol. The JavaScript starts executing before the debugger can connect, so these breakpoints are essentially ignored. However, there is a workaround. You may add a [`debugger`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/debugger) statement before the main class is instantiated (usually, that's the `${body}` token) in a custom HTML template file:

``` html
<!DOCTYPE html>
<html>
<head>
${head}
</head>
<body>
<script>
	debugger;
</script>
${body}
</body>
</html>
```

> Use your custom template by specifying the [`html-template`](asconfig.json#html-template) compiler option.

The debugger will automatically pause at this line. Press the green continue button in the debugger controls, or use the `F5` keyboard shortcut, to resume debugging and access the breakpoints that previously didn't work.

**Note:** The `debugger` statement cannot be used in ActionScript code. It must be added inside a JavaScript `<script>` tag on the HTML page.