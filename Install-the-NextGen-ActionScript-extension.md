## Prerequisites

The NextGen ActionScript extension has the following minimum requirements:

* [Visual Studio Code 1.11](https://code.visualstudio.com)
* [Java 8](https://java.com/)
* [Apache FlexJS 0.7](https://cwiki.apache.org/confluence/display/FLEX/Getting+Started+With+FlexJS)

The compiler in Apache FlexJS provides data to power Visual Studio Code's features like IntelliSense, find all references, goto definition, and more. While this particular SDK is required for the code editor to function, you are not required to compile your project with Apache FlexJS, and you can load frameworks from other ActionScript SDKs. See [Create `tasks.json` to compile an ActionScript project](Create-tasks.json-to-compile-an-ActionScript-project) for complete details about how to compile a project with any SDK.

## Installation

Run Visual Studio Code, and follow these steps to install the NextGen ActionScript extension:

1. Open the **Extensions** view.
2. Search for *NextGen ActionScript*.
3. Click the **Install** button.

## Configure the location of Apache FlexJS

In some cases, the extension may be able to locate Apache FlexJS automatically. It will check both the `FLEX_HOME` and `PATH` environment variables. If the SDK cannot be found, it is also possible to specify its location manually in the settings.

1. Open your **User Settings** or **Workspace Settings** in Visual Studio Code.

1. Add the `"nextgenas.sdk.editor"` setting:

	```json
	"nextgenas.sdk.editor": "path/to/flexjs"
	```
	Set it to the directory where Apache FlexJS is installed on your computer.

In the following cases, the location of Apache FlexJS does not need to be configured manually.

* Adding the `js/bin` directory in Apache FlexJS to your `PATH` environment variable.
* Setting the `FLEX_HOME` environment variable to the root directory of Apache FlexJS.

If you installed Apache FlexJS with NPM (Node Package Manager), it will automatically be added to the `PATH` environment variable.