To configure the [ActionScript & MXML extension for Visual Studio Code](https://as3mxml.com/), open the **File** menu (On macOS, open the **Code** application menu) and go to **Preferences** → **Workspace Settings**.

> Alternatively, you may manually create a file named *settings.json* inside your workspace's *.vscode/* directory (you'll need to create this directory, if it doesn't exist in your workspace yet).

## Settings

### as3mxml.sdk.framework

Specifies the folder path of the ActionScript SDK used by the current workspace. Supports the [Adobe AIR SDK & Compiler](http://www.adobe.com/devnet/air/air-sdk-download.html), [Apache Royale](https://royale.apache.org/), the classic [Apache Flex](https://flex.apache.org/) or [Adobe Flex](https://www.adobe.com/devnet/flex/flex-sdk-download.html) SDKs, and the [Feathers SDK](https://feathersui.com/sdk/).

``` json
{
	"as3mxml.sdk.framework": "/path/to/sdk"
}
```

This setting may also be customized by clicking the name of the currently selected SDK in the status bar to [open the SDK picker](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code).

### as3mxml.sdk.searchPaths

Specifies a folder path containing one or more SDKs to add as custom options in [the SDK picker](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code).

``` json
{
	"as3mxml.sdk.searchPaths": "/path/to/custom/sdks"
}
```

Alternatively, you can use an array of paths, if you happen store SDKs in more than one location:

``` json
{
	"as3mxml.sdk.searchPaths": [
		"/path/to/custom/sdks",
		"/more/custom/sdks"
	]
}
```

### as3mxml.sdk.animate

Specifies the absolute path of the Adobe Animate executable.

``` json
{
	"as3mxml.sdk.animate": "/path/to/Animate.exe"
}
```

### as3mxml.asconfigc.useBundled

**(Advanced)** Indicates if the extension will use the bundled version of **asconfigc** or a different version that is installed on the system path. Defaults to `true`.

If you have the [npm version of **asconfigc**](https://www.npmjs.com/package/asconfigc) installed globally, and you'd prefer to use that version of the program instead of the version that is bundled with the Visual Studio Code extension, change the value of this setting to `false`.

``` json
{
	"as3mxml.asconfigc.useBundled": false
}
```

### as3mxml.asconfigc.verboseOutput

**(Advanced)** Specifies whether **asconfigc** will display more detailed output during builds. Displays command line options passed to tools, like the compiler and the Adobe AIR packager, lists the files copied to the output folder, and more.

``` json
{
	"as3mxml.asconfigc.verboseOutput": true
}
```

### as3mxml.asconfigc.jvmargs

**(Advanced)** Specifies extra arguments that **asconfigc** will pass to the Java virtual machine when running Java programs.

The following example customizes the Java memory heap size for builds:

``` json
{
	"as3mxml.asconfigc.jvmargs": "-Xms512m -Xmx1024m"
}
```

### as3mxml.languageServer.jvmargs

**(Advanced)** Specifies extra arguments that **asconfigc** will pass to the Java virtual machine when launching the language server (code intelligence).

The following example customizes the Java memory heap size for the code intelligence:

``` json
{
	"as3mxml.languageServer.jvmargs": "-Xms512m -Xmx1024m"
}
```

### as3mxml.languageServer.concurrentRequests

**(Advanced)** Specifies if requests to the language server will be processed concurrently or in a queue. Disabling concurrency will result in slower code intelligence, but it may be more stable if code intelligence stops working.

The following example disables current request processing by the language server:

``` json
{
	"as3mxml.languageServer.concurrentRequests": false
}
```

### as3mxml.java.path

**(Advanced)** If the extension cannot find Java automatically, this setting may be used to specify the exact path to the `java` executable that the extension should use (Note: it must be an executable, and not directory).

On macOS or Linux, you might specify a path like this:

``` json
{
	"as3mxml.java.path": "/usr/bin/java"
}
```

On Windows, you should specify the path to `java.exe` (the exact path may be different on your system):

``` json
{
	"as3mxml.java.path": "c:\\Program Files\\Java\\jre1.8.0_131\\bin\\java.exe"
}
```

### as3mxml.sdk.editor

**(Advanced)** Specifies the folder path of the [Apache Royale](https://royale.apache.org/) SDK used internally by the extension to provide code intelligence features. Unless you know what you're doing, you should probably set [`as3mxml.sdk.framework`](#as3mxmlsdkframework) instead.

``` json
{
	"as3mxml.sdk.editor": "/path/to/sdk"
}
```

If you are working on a project that uses a nightly build of Apache Royale, you may be required to specify the `as3mxml.sdk.editor` setting to avoid compiler errors. Sometimes, new versions of Royale add new compiler options that older versions of compiler may not recognize.

### as3mxml.projectImport.prompt

Specifies whether to automatically display a prompt to import a project folder from Adobe Flash Builder when asconfig.json is not present.

``` json
{
	"as3mxml.projectImport.prompt": false
}
```

### as3mxml.quickCompile.enabled

Specifies whether the [experimental quick compile](Quicker-debugger-builds-for-ActionScript-projects-in-Visual-Studio-Code) commands are enabled or not.

``` json
{
	"as3mxml.quickCompile.enabled": false
}
```