1. [Install the NextGen ActionScript extension for Visual Studio Code](Install-the-NextGen-ActionScript-extension).

1. Create a new directory for your project, and open it in Visual Studio Code.

	To open a directory, select the **File** menu → **Open...** or click **Open Folder** button in the **Explorer** pane.

1. Create a file named [`asconfig.json`](asconfig.json) at the root of your project, and add the following content:

	``` json
	{
		"config": "js",
		"compilerOptions": {
			"debug": true
		},
		"files":
		[
			"src/Main.as"
		]
	}
	```

1. Create directory named `src`.

1. Inside `src`, create a file named `Main.as`, and add the following code:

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

1. Inside the project's root directory, create a file named `debug.html`, and add the following code:

	``` html
	<!doctype html>
	<html>
	<head>
		<meta charset="utf-8"/>
		<title>Debug</title>
		<script src="bin/js-debug/library/closure/goog/base.js"></script>
		<script src="bin/js-debug/Main-dependencies.js"></script>
	</head>
	<body>
	<script>
		new Main();
	</script>
	</body>
	</html>
	```

## Next Steps

* [Create `tasks.json` to compile an ActionScript project](Create-tasks.json-to-compile-an-ActionScript-project)
* [Debug a transpiled ActionScript project with Google Chrome](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Google-Chrome)
* [Debug a transpiled ActionScript project with Mozilla Firefox](Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Mozilla-Firefox)