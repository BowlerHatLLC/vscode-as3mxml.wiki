Add a file named `asconfig.json` to the root of your project to enable the NextGen ActionScript extension for Visual Studio Code. This file is used to configure the project and specify compiler arguments.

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
		"src/Main.as"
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

## Compiler Options

The following options apply to all projects. See [JavaScript Compiler Options](#javascript-compiler-options) or [SWF Compiler Options](#swf-compiler-options) for options that are specific to different project types.

### "debug"

The generated output of the build will contain extra debug data.

``` json
"compilerOptions": {
	"debug": true
}
```

### "dump-config"

Combines all configuration options and saves them to the specified file.

``` json
"compilerOptions": {
	"dump-config": "path/to/dumped-config.xml"
}
```

### "external-library-path"

Specifies a list of SWC files, or directories containing SWC files, to exclude from linking in the generated output. This option provides compile-time link checking for external components that are dynamically linked.

``` json
"compilerOptions": {
	"external-library-path": [
		"typedefs"
	]
}
```

### "library-path"

Links SWC libraries to the generated output of the build. The compiler only links in those classes for the SWC file that are required. You can specify a directory or individual SWC files.

``` json
"compilerOptions": {
	"library-path": [
		"libs"
	]
}
```

### "load-config"

Specifies the locations of XML configuration files that define extra compiler options.

``` json
"compilerOptions": {
	"load-config": [
		"path/to/project-config.xml"
	]
}
```

### "output"

The path where the generated output should be saved.

``` json
"compilerOptions": {
	"output": "bin"
}
```
### "source-path"

Adds directories or files to the source path. The compiler searches directories in the source path for MXML, AS, or CSS source files that are used in your applications and includes those that are required at compile time.

``` json
"compilerOptions": {
	"source-path": [
		"src"
	]
}
```

### "strict"

Performs compile-time type checking on assignments and options supplied to method calls. The default value is `true`.

``` json
"compilerOptions": {
	"strict": false
}
```

## JavaScript Compiler Options

The following options apply only when transpiling ActionScript to JavaScript.

### "source-map"

Emits source maps in the debug build for each ActionScript file. The default value is `false`.

``` json
"compilerOptions": {
	"source-map": true
}
```

## SWF Compiler Options

The following options apply only when compiling ActionScript to SWF.

### "default-frame-rate"

Sets the SWF application's frame rate. The default value is `24`.

``` json
"compilerOptions": {
	"default-frame-rate": 30
}
```

### "default-size"

Defines the default application size, in pixels.

``` json
"compilerOptions": {
	"default-size": {
		"width": 960,
		"height": 640
	}
}
```

### "swf-version"

Specifies the SWF file format version. Features requiring a later version of the SWF file format are not compiled into the application. This is different from the target-player version in that it refers to the SWF specification versioning scheme.

``` json
"compilerOptions": {
	"swf-version": 32
}
```

### "target-player"

Specifies the SWF runtime version. Features requiring a later version of the runtime are not compiled into the application.

``` json
"compilerOptions": {
	"target-player": 21
}
```