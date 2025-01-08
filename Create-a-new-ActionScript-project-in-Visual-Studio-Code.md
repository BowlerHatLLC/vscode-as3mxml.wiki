To create a new project using the [ActionScript & MXML extension for Visual Studio Code](https://as3mxml.com/), you must open a folder for your project and create a file named [*asconfig.json*](asconfig.json). This configuration file is used to set up your project's [compiler options](asconfig.json#compiler-options) and [Adobe AIR packaging options](asconfig.json#adobe-air-options). Until you add the [*asconfig.json*](asconfig.json) file to your project, code intelligence in *.as* and *.mxml* files will not be enabled.

## Quick Start

1. In a Visual Studio Code window with no projects currently open, go to the **Explorer** view to find a **Create ActionScript Project** button.

   <img src="https://github.com/user-attachments/assets/17489be4-47f0-4a80-8970-cda64963b5fc" height="250" alt="Create ActionScript Project button in Visual Studio Code's Explorer">

2. Alternatively, go to the **View** menu and choose **Command Palette…**. Search for and run the **ActionScript: Create New Project…** command.

   <img src="https://github.com/user-attachments/assets/9c38da9b-4dfa-44f0-903a-1359cc74995a" height="150" alt="Create ActionScript Project button in Visual Studio Code's Explorer">

3. The command will ask for a few things before creating the project.

  - It will open a dialog to select an empty directory for the new project.

  - It will ask to [select an ActionScript SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) for the new project.

  - In some cases, depending on which type of SDK is chosen, it may ask to select a specific project type, such as mobile or desktop.

4. When the command completes, your new project will be added to the current window.

## Project types

A variety of project types are supported, and the following pages will explain how to set up each type:

* [Adobe AIR (Mobile)](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-mobile-platforms)
* [Adobe AIR (Desktop)](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-AIR-for-desktop-platforms)
* [Adobe Flash Player](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Adobe-Flash-Player)
* [Feathers SDK](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-the-Feathers-SDK)
* [Classic Flex SDK](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-the-classic-Apache-Flex-SDK)
* [Adobe Animate](Create-a-new-Adobe-Animate-project-in-Visual-Studio-Code)
* [Apache Royale](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Apache-Royale)
* [HTML and JS (no framework)](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-JavaScript-and-HTML)
* [Node.js](Create-a-new-ActionScript-project-in-Visual-Studio-Code-that-targets-Node.js)
* [Library (SWC)](Create-a-new-ActionScript-library-project-in-Visual-Studio-Code)
* [Royale Library (SWC)](Create-a-new-Apache-Royale-library-project-in-Visual-Studio-Code)

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Package an Adobe AIR application in Visual Studio Code](Package-an-Adobe-AIR-application-in-Visual-Studio-Code)