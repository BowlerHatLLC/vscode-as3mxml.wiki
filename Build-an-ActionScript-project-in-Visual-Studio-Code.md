To build a project in Visual Studio Code, you will need to [configure your workspace's SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) and to create an [`asconfig.json`](asconfig.json) file for one of the supported [project types](../#project-types).

## Prerequisites

Install the [`asconfigc`](https://www.npmjs.com/package/asconfigc) utility from npm. This requires [Node.js](https://nodejs.org/).

``` bash
npm install -g asconfigc
```

The extension will use `asconfigc` to read the project's [`asconfig.json`](./asconfig.json) file and run the compiler using the specified options.

## Quick build

Go to the **Tasks** menu and select **Run Build Task...**

> Alternatively, use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on macOS).

Select one of the following two options, depending on the type of output that you need:

* ActionScript: debug build using asconfig.json
* ActionScript: release build using asconfig.json

The extension will run the compiler from [your workspace's SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) using `asconfigc`.

## Further Reading

* [Visual Studio Code: Integrate with External Tools via Tasks](https://code.visualstudio.com/docs/editor/tasks)