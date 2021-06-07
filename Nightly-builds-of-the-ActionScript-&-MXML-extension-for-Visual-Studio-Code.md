Nightly builds of the [ActionScript & MXML extension for Visual Studio Code](https://as3mxml.com/) are produced after every commit pushed to the [vscode-as3mxml Github repository](https://github.com/BowlerHatLLC/vscode-as3mxml). You can find the latest nightly builds on the [Actions](https://github.com/BowlerHatLLC/vscode-as3mxml/actions) page.

1. On the [Actions](https://github.com/BowlerHatLLC/vscode-as3mxml/actions) page, click on the newest successful **Java CI** workflow run.

1. Find the **Artifacts** section for the workflow run, and download the **vscode-as3mxml** artifact.

1. Extract _vscode-as3mxml.zip_ to your file system. It contains a _.vsix_ file.

1. In Visual Studio Code, open the command palette by going to the **View** menu and selecting **Command Palette...**.

1. Run the **Extensions: Install from VSIX...** command.

1. Choose the _.vsix_ file that you extracted from the build artifact.