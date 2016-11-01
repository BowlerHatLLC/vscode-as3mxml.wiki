Add a file named `settings.json` inside your project's `.vscode` directory to configure the NextGen ActionScript extension for Visual Studio Code.

## Settings

### nextgenas.flexjssdk

The path to an Apache FlexJS SDK. The ActionScript extension uses this SDK to power the code intelligence features of Visual Studio Code. By default, the extension will attempt to locate an Apache FlexJS SDK using the `FLEX_HOME` and `PATH` environment variables. You may use this setting to specify the path to a specific SDK, if necessary.

``` json
{
	"nextgenas.flexjssdk": "/path/to/sdk"
}
```

Note: Projects are not required to compile using the Apache FlexJS SDK specified by the `nextgenas.flexjssdk` setting. To learn how to compile your project, see [Create tasks.json to compile an ActionScript project](Create-tasks.json-to-compile-an-ActionScript-project).

### nextgenas.java

**Warning! This setting is not yet supported by the VSCode extension. It will be available starting with version 0.2.0.**

By default, the extension attempts to locate the `java` executable using the `JAVA_HOME` and `PATH` environment variables. However, you may optionally specify the path to a specific `java` executable, if necessary.

``` json
{
	"nextgenas.java": "/usr/bin/java"
}
```