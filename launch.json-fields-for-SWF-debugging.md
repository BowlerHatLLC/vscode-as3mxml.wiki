### "profile"

The Adobe AIR application profile to simulate.

``` json
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"profile": "mobileDevice"
}
```

The following `profile` values are supported:

* "desktop"
* "extendedDesktop"
* "mobileDevice"

### "screenDPI"

The screen density (sometimes called DPI or PPI) of the mobile device to simulate. Customizes the value returned by [`flash.system.Capabilities.screenDPI`](https://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/system/Capabilities.html#screenDPI). Typically used in combination with `screensize`.

``` json
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"screenDPI": 326
}
```

### "screensize"

The normal and full-screen dimensions of the simulated mobile device. Typically used in combination with `screenDPI`.

``` json
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"screensize": "480x762:480x800"
}
```

A number of special `screensize` values are available, like "iPhone", "iPhoneRetina", and "iPad". See [Building Adobe AIR Applications: AIR Debug Launcher (ADL)](https://help.adobe.com/en_US/air/build/WSfffb011ac560372f-6fa6d7e0128cca93d31-8000.html) for a complete list.

### "versionPlatform"

The platform to simulate in the AIR Debug Launcher. Customizes the value returned by [`flash.system.Capabilities.version`](https://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/system/Capabilities.html#version).

``` json
{
	"type": "swf",
	"request": "launch",
	"name": "Launch SWF",
	"versionPlatform": "IOS"
}
```

The following `versionPlatform` values are supported:

* "IOS"
* "AND"
* "WIN"
* "MAC"

## Further Reading

* [Building Adobe AIR Applications: AIR Debug Launcher (ADL) (adobe.com)](https://help.adobe.com/en_US/air/build/WSfffb011ac560372f-6fa6d7e0128cca93d31-8000.html)