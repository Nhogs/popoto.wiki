The toolbar is a list of button on the top of the graph containing actions.

<a href="#show-relation">
  <img src ="img/tool-bar/button/show-relation-button.png"/>
</a>
<a href="#reset-graph">
  <img src="img/tool-bar/button/reset-graph-button.png"/>
</a>
<a href="#show-taxonomy">
  <img src="img/tool-bar/button/show-taxonomy-button.png"/>
</a>
<a href="#recenter-graph">
  <img src="img/tool-bar/button/recenter-graph-button.png"/>
</a>
<a href="#full-screen">
  <img src ="img/tool-bar/button/full-screen-button.png" />
</a>
<a href="#save">
  <img src="img/tool-bar/button/save-button.png"/>
</a>
<a href="#fit-text">
  <img src="img/tool-bar/button/fit-text-button.png"/>
</a>

## Show relation

<img src ="img/tool-bar/button/show-relation-button.png"/>

Show relation is an option to show or hide the relations available for a node. 

<img src ="img/tool-bar/gif/show-relation.gif" />

The option is available in the toolbar by default.
To remove the option of the toolbar add :
```js
 popoto.tools.TOGGLE_VIEW_RELATION = false;
```

To hide the relation by default add :
```js
 popoto.graph.DISABLE_RELATION = false;
```

## Reset graph

<img src="img/tool-bar/button/reset-graph-button.png"/>

Reset graph is an option to reset the graph in his initial state.

<img src ="img/tool-bar/gif/reset-graph.gif" />

The option is available in the toolbar by default

To remove the option of the toolbar add
```js
popoto.tools.RESET_GRAPH = false;
```

To customize the reset graph action see this [example](https://github.com/Nhogs/popoto-examples/tree/master/reset-customization)

## Show taxonomy

<img src="img/tool-bar/button/show-taxonomy-button.png"/>

Show taxonomy is an option to show or hide the taxonomy panel from the HTML page.

<img src ="img/tool-bar/gif/show-taxonomy.gif" />

To add the option in the toolbar add :
```js
 popoto.tools.TOGGLE_TAXONOMY = true;
```

See the [taxonomy example](https://github.com/Nhogs/popoto-examples/tree/master/taxonomy) for details.

## Center graph

<img src="img/tool-bar/button/recenter-graph-button.png"/>

Center graph is an option to move the graph in the center of the screen and reset zoom to default.

<img src ="img/tool-bar/gif/recenter-graph.gif" />

The option is available in the toolbar by default.

To remove the option of the toolbar add
```js
popoto.tools.CENTER_GRAPH = false;
```

## Full screen

<img src ="img/tool-bar/button/full-screen-button.png" />

Full screen is an option to display the graph in full screen, only the graph is shown on the page.

To add the option in the toolbar add
```js
popoto.tools.TOGGLE_FULL_SCREEN = true;
```

## Save

<img src="img/tool-bar/button/save-button.png"/>

Save is an option to save the current state of the graph.

<img src ="img/tool-bar/gif/save.gif" />

To add the option in the toolbar add
```js
popoto.tools.SAVE_GRAPH = true;
```

See [save example](https://github.com/Nhogs/popoto-examples/tree/master/save) for details

## Fit text

<img src="img/tool-bar/button/fit-text-button.png"/>

Fit text is an option to wrap and fit the text inside a node. The font will be resized to fit entirely in the node.

<img src ="img/tool-bar/gif/fit-text.gif" />

To add the option in the toolbar add
```js
popoto.tools.TOGGLE_FIT_TEXT = true;
```

To use activate by default the option add
```js
popoto.graph.USE_FIT_TEXT = true;
```

see [fit text example](https://github.com/Nhogs/popoto-examples/tree/master/fit-text) for details.

The code to fit the text is inspired by a [Mike Bostock](https://github.com/mbostock) example available [here](https://beta.observablehq.com/@mbostock/fit-text-to-circle)