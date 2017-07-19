## Prerequisites

The NextGen ActionScript extension has the following minimum requirements:

* [Visual Studio Code 1.14](https://code.visualstudio.com)
* [Java 1.8 runtime](https://java.com/)

## Installation

Run Visual Studio Code, and follow these steps to install the NextGen ActionScript extension:

1. Open the **Extensions** view.
1. Search for *NextGen ActionScript*.
1. Click the **Install** button.

You will be asked to restart Visual Studio Code, and then you're ready to create your first project.

## Configure the location of your ActionScript and MXML SDK

![Screenshot of Visual Studio Code status bar with the FlexJS SDK selected](https://bowlerhatllc.github.io/vscode-nextgenas/img/sdk-picker-status-bar.png)

1. Go to the **File** menu and choose **Open...**.
1. Create a new, empty folder, or select an existing folder to use for your project workspace.
1. On the right side of the status bar, click the name of the currently selected SDK. The status bar item may say *No SDK* if the extension could not find a default SDK automatically.
1. The SDK picker will be displayed. Choose an SDK from the list for your current workspace.

![Screenshot of the ActionScript SDK Picker in Visual Studio Code that displays a list of available SDKs](https://bowlerhatllc.github.io/vscode-nextgenas/img/sdk-picker.png)

You may see several SDKs populated automatically from known locations (such as the SDKs installed with Adobe Flash Builder). There should also be an option that says *Add more SDKs to this list...*. You can select this option to open the settings and tell the extension where to find your SDKs using the [`nextgenas.sdk.searchPaths`](./Extension-settings#nextgenassdksearchpaths) setting.