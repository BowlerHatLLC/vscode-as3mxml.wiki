The [ActionScript & MXML extension for Visual Studio Code](https://nextgenactionscript.com/vscode/) supports packaging Adobe AIR applications for deployment to Windows, macOS, iOS, and Android. This obviously includes exporting a release build that can be submitted to app stores and installed by users, but you can also package an app for debugging on mobile devices using either a wi-fi or a USB connection.

To package an Adobe AIR application in Visual Studio Code, you first need to create an [Adobe AIR desktop project](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-desktop-platforms) or an [Adobe AIR mobile project](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms).

## Prerequisites

Install the [**asconfigc**](https://www.npmjs.com/package/asconfigc) utility from npm. This requires [Node.js](https://nodejs.org/) version 6 or newer.

``` bash
npm install -g asconfigc
```

Visual Studio Code will run **asconfigc**, which reads the project's [*asconfig.json*](./asconfig.json) file and run both the compiler and the [AIR Developer Tool (adt)](https://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7fd9.html) from [your workspace's SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) using the specified options.

## AIR Desktop

Start by [creating a new project for an Adobe AIR desktop application](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-desktop-platforms).

Go to the **Tasks** menu and select **Run Task...**

A list of available tasks for your current workspace will appear, and you should see a few tasks for Adobe AIR.

![Screenshot of packaging tasks for AIR desktop in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/task-provider-air-desktop.png)

> If you don't see any Adobe AIR tasks, you may have forgotten to create an *asconfig.json* file for your project, or it may not be configured correctly for a desktop application.

You may choose to package an *.air* file that can be deployed to both Windows or macOS and runs on the shared Adobe AIR runtime, or you create a fully self-contained *captive runtime* bundle for your current operating system that doesn't require Adobe AIR to be installed separately.

When you select a task, the extension will run the compiler and the AIR Developer Tool (adt) from [your workspace's SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) using [**asconfigc**](https://www.npmjs.com/package/asconfigc).

## AIR Mobile

Start by [creating a new project for an Adobe AIR mobile application](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms).

Go to the **Tasks** menu and select **Run Task...**

A list of available tasks for your current workspace will appear, and you should see several tasks for Adobe AIR.

![Screenshot of packaging tasks for AIR mobile in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/task-provider-air-mobile.png)

> If you don't see any Adobe AIR tasks, you may have forgotten to create an *asconfig.json* file for your project, or it may not be configured correctly for a mobile application.

You may choose to package an application for either Android or iOS. A debug build can be configured to [attach to the debugger](Debug-an-Adobe-AIR-application-running-on-a-mobile-device-with-Visual-Studio-Code) in Visual Studio Code over either wi-fi or USB while the app is running on a mobile device. Packaging a release build produces an application that may be published to app stores.

When you select a task, the extension will run the compiler and the AIR Developer Tool (adt) from [your workspace's SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) using [**asconfigc**](https://www.npmjs.com/package/asconfigc).

## Further Reading

* [Visual Studio Code: Integrate with External Tools via Tasks](https://code.visualstudio.com/docs/editor/tasks)