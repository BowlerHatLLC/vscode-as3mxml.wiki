Add a file named `asconfig.json` to the root of your project to enable the NextGenAS extension for Visual Studio Code. This file is used to configure the project and specify compiler arguments.

## Example

``` json
{
	"config": "js",
	"compilerOptions": {
		"debug": true,
		"library-path": [
			"libs"
		],
	},
	"files":
	[
		"src/Main.as"
	]
}
```

## Properties

### "config" (required)

The default configuration file to use from the SDK.

``` json
{
	"config": "node"
}
```

The following values for `"config"` are supported:

* `"js"`
* `"node"`
* `"flex"`
* `"air"`
* `"airmobile"`

### "files"

The specified files, and all of their dependencies, will be compiled.

``` json
{
	"files": [
		"src/Main"
	]
}
```

### "compilerOptions"

Specify command line options to instruct the Apache FlexJS compiler how to compile the project.

``` json
{
	"compilerOptions": {
		"debug": true,
		"library-path": [
			"libs"
		]
	}
}
```