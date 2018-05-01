<a>
  <img src="img/tool-bar/button/fit-text-button.png"/>
</a>

Fit text is an option to wrap and fit the text inside a popoto node circle to avoid text cutting by node.

<p align="center">
  <img src ="img/tool-bar/gif/fit-text.gif" />
</p>

To add the option in the toolbar add
```js
popoto.tools.TOGGLE_FIT_TEXT = true;
```

To use by default the option add
```js
popoto.graph.USE_FIT_TEXT = true;
```

Try live example [here](https://github.com/Nhogs/popoto-examples/tree/master/fit-text)

The code to fit the text is inspired by a [Mike Bostock](https://github.com/mbostock) example found [here](https://beta.observablehq.com/@mbostock/fit-text-to-circle)