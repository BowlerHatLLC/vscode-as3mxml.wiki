With [Apache Royale](https://royale.apache.org), you aren't required to use the included framework. You can also create a pure ActionScript project that gives you full access to the HTML DOM and other web browser APIs. Learn how to create this type of project that runs in web browsers without a plugin.

## Development Setup

1. [Install the ActionScript & MXML extension for Visual Studio Code](Install-the-ActionScript-and-MXML-extension-for-Visual-Studio-Code).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. [Set your workspace's SDK](Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code) to Apache Royale, if this SDK hasn't been discovered automatically. [Download Apache Royale here](https://royale.apache.org/download/), if you don't have it yet.

1. Create a file named [*asconfig.json*](asconfig.json) in the root directory of your project, and add the following content:

	``` json
	{
		"config": "js",
		"compilerOptions": {
			"source-path": [
				"src"
			],
			"html-template": "template.html"
		},
		"mainClass": "Main",
	}
	```

1. Create directory named *src*.

1. Inside *src*, create a file named *Main.as*, and add the following code:

	``` actionscript
	package
	{
		public class Main
		{
			public function Main()
			{
				var element:HTMLParagraphElement = document.createElement( "p" ) as HTMLParagraphElement;
				element.textContent = "Hello World";
				document.body.appendChild( element );
			}
		}
	}
	```

1. Inside the project's root directory, create a file named *template.html*, and add the following code:

	``` html
	<!doctype html>
	<html>
	<head>
	<meta charset="utf-8"/>
	<title>Royale JS Project</title>
	${head}
	</head>
	<body>
	${body}
	</body>
	</html>
	```

## Next Steps

* [Build an ActionScript project in Visual Studio Code](Build-an-ActionScript-project-in-Visual-Studio-Code)
* [Debug a transpiled ActionScript project with Google Chrome](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Google-Chrome)
* [Debug a transpiled ActionScript project with Mozilla Firefox](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Mozilla-Firefox)