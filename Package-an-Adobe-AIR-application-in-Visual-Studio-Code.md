The [ActionScript & MXML extension for Visual Studio Code](https://nextgenactionscript.com/vscode/) supports packaging Adobe AIR applications for deployment to Windows, macOS, iOS, and Android. This includes exporting a release build that can be submitted to app stores and installed by users. You can also package an app for debugging on mobile devices using either wi-fi or USB.

To package an Adobe AIR application in Visual Studio Code, you first need to create an [AIR desktop](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-desktop-platforms) or [AIR mobile](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms)  project.

-----

Under construction!

-----

## AIR Desktop

Start by [creating a new project for an Adobe AIR desktop application](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-desktop-platforms).

Go to the **Tasks** menu and select **Run Task...**

A list of available tasks for your current workspace will appear, and you should see a few tasks for Adobe AIR.

![Screenshot of packaging tasks for AIR desktop in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/task-provider-air-desktop.png)

> If you don't see any Adobe AIR tasks, you may have forgotten to create an *asconfig.json* file for your project.

You may choose to package an *.air* file that can be deployed to both Windows or macOS and runs on the shared Adobe AIR runtime, or you create a fully self-contained *captive runtime* bundle for your current operating system that doesn't require Adobe AIR to be installed separately.

## AIR Mobile

Start by [creating a new project for an Adobe AIR mobile application](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms).

Go to the **Tasks** menu and select **Run Task...**

![Screenshot of packaging tasks for AIR mobile in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/task-provider-air-mobile.png)