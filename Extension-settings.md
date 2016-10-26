Add a file named `settings.json` inside your project's `.vscode` directory to configure the NextGen ActionScript extension for Visual Studio Code.

## Settings

### nextgenas.flexjssdk

By default, the extension attempts to locate an Apache FlexJS SDK using `FLEX_HOME` and `PATH` environment variables. However, you may optionally specify the path to a specific SDK, if necessary.

``` json
{
	"nextgenas.flexjssdk": "/path/to/sdk"
}
```

### nextgenas.java

**Warning! This setting is not yet supported by the VSCode extension. It will be available starting with version 0.2.0.**

By default, the extension attempts to locate the `java` executable using the `JAVA_HOME` and `PATH` environment variables. However, you may optionally specify the path to a specific `java` executable, if necessary.

``` json
{
	"nextgenas.java": "/usr/bin/java"
}
```