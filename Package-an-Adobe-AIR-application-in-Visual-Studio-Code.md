The [ActionScript & MXML extension for Visual Studio Code](https://nextgenactionscript.com/vscode/) supports packaging Adobe AIR applications for deployment to Windows, macOS, iOS, and Android. This includes exporting a release build that can be submitted to app stores and installed by users. You can also package an app for debugging on mobile devices using either wi-fi or USB.

To package an Adobe AIR application in Visual Studio Code, you first need to create an [AIR mobile](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms) or [AIR desktop](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-desktop-platforms) project.

-----

Under construction!

-----

## AIR Desktop

Go to the **Tasks** menu and select **Run Task...**

![Screenshot of packaging tasks for AIR desktop in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/task-provider-air-desktop.png)

You may choose to package an *.air* file that can be deployed to both Windows or macOS and runs on the shared Adobe AIR runtime, or you create a fully self-contained *captive runtime* bundle for your current operating system that doesn't require Adobe AIR to be installed separately.

## AIR Mobile

Go to the **Tasks** menu and select **Run Task...**

![Screenshot of packaging tasks for AIR mobile in Visual Studio Code](https://bowlerhatllc.github.io/vscode-nextgenas/img/task-provider-air-mobile.png)