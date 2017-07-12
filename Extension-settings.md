To configure the NextGen ActionScript extension for Visual Studio Code, open the **File** menu (On macOS, open the **Code** application menu) and go to **Preferences** → **Workspace Settings**. Alternatively, you may manually create a file named `settings.json` inside your project's `.vscode` directory.

## Settings

### nextgenas.sdk.framework

Specifies the folder path of an ActionScript SDK to load a different framework than the one in the Apache FlexJS SDK. This setting may be optionally used to create a project using the Feathers SDK or the classic Apache Flex SDK.

``` json
{
	"nextgenas.sdk.framework": "/path/to/sdk"
}
```

### nextgenas.sdk.editor

The path to an Apache FlexJS SDK. The ActionScript extension uses this SDK to power the code intelligence features of Visual Studio Code. By default, the extension will attempt to locate an Apache FlexJS SDK using the `FLEX_HOME` and `PATH` environment variables. You may use this setting to specify the path to a specific SDK, if necessary.

``` json
{
	"nextgenas.sdk.editor": "/path/to/sdk"
}
```

Note: Projects are not required to compile using the Apache FlexJS SDK specified by the `nextgenas.flexjssdk` setting. To learn how to compile your project, see [Create tasks.json to compile an ActionScript project](Create-tasks.json-to-compile-an-ActionScript-project).

### nextgenas.java

By default, the extension attempts to locate the `java` executable using the `JAVA_HOME` and `PATH` environment variables. However, you may optionally specify the path to a specific `java` executable, if necessary.

``` json
{
	"nextgenas.java": "/usr/bin/java"
}
```

This setting must point to an executable, and it cannot be a directory.