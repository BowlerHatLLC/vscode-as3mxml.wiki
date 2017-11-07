## Unknown argument: air

Please update [**asconfigc**](https://www.npmjs.com/package/asconfigc) to version 0.6.0 or newer.

## Debugger will not stop at breakpoints on startup

If you're launching your Apache FlexJS app in a web browser, such as Chrome or Firefox, the debugger may not stop at certain breakpoints when the page first loads.

As a workaround, add a [`debugger`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/debugger) statement before the main class is instantiated in your HTML file:

``` html
<script>
	debugger;
	new MainClass();
</script>
```

The debugger will automatically pause at this line. Press the green continue button in the debugger controls, or use the `F5` keyboard shortcut, to resume debugging and access the breakpoints that previously didn't work.

Note: The `debugger` statement cannot be used in ActionScript. It must be added in the JavaScript on the HTML page.