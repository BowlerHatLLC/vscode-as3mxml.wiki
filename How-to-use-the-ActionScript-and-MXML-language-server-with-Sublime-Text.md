Learn how to configure [Sublime Text](https://www.sublimetext.com/) to add code intelligence for ActionScript and MXML using the language server included with the [ActionScript & MXML language extension for Visual Studio Code](https://as3mxml.com/).

1. Install the [LSP package](https://github.com/tomv564/LSP) for Sublime Text.

2. Download the [latest release](https://github.com/BowlerHatLLC/vscode-as3mxml/releases) of ActionScript & MXML for Visual Studio Code from Github. On the [releases page](https://github.com/BowlerHatLLC/vscode-as3mxml/releases) you should find a *.vsix* file to download.

3. Rename the *.vsix* file extension to *.zip* and use your favorite archive tool to extract the contents.

3. In Sublime Text, go to the **Preferences** menu → **Package Settings** → **LSP** → **Settings**. This will open the LSP package settings.

4. In _LSP.sublime-settings — User_, add the configuration for the ActionScript & MXML language server:

    ```json
    {
      "clients": {
        "as3mxml": {
          "enabled": true,
          "command": [
            "java",
            "-Droyalelib=/absolute/path/to/some_sdk/frameworks",
            "-Dfile.encoding=UTF8",
            "-cp",
            "/absolute/path/to/vscode-as3mxml-X.Y.Z/extension/bundled-compiler/*;/absolute/path/to/vscode-as3mxml-X.Y.Z/extension/bin/*",
            "com.as3mxml.vscode.Main"
          ],
          "languages": [
            {
              "languageId": "actionscript",
              "scopes": ["source.actionscript.2"],
              "syntaxes": ["Packages/ActionScript/ActionScript.sublime-syntax"]
            },
            {
              "languageId": "mxml",
              "scopes": ["text.xml"],
              "syntaxes": ["Packages/XML/XML.sublime-syntax"]
            }
          ]
        }
      }
    }
    ```

    Be sure to change _/absolute/path/to/vscode-as3mxml-X.Y.Z/extension/_ to the real location where you extracted the *.vsix* file on your computer. It **must** be an absolute path.

    On macOS, replace the `;` character in the paths passed to the `-cp` option with the `:` character instead.

    Additionally, you must change _absolute/path/to/some_sdk_ to the location of your ActionScript SDK (such as the Adobe AIR SDK & Compiler, Apache Royale, the classic Flex SDK, or the Feathers SDK). Be sure to keep _/frameworks_ at the end of the path.
