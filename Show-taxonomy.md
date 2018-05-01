<a>
  <img src="img/tool-bar/button/show-taxonomy-button.png"/>
</a>

Show taxonomy is an option to show or hide taxonomy panel from the HTML page. 

<p align="center">
  <img src ="img/tool-bar/gif/show-taxonomy.gif" />
</p>

To add the option in the toolbar add :
```js
 popoto.tools.TOGGLE_TAXONOMY = true;
```

To add the taxonomy panel add the following div in your ppt-container-graph :
```html
 <div id="popoto-taxonomy" class="ppt-taxo-nav">
 </div>
```

Try live example [here](https://github.com/Nhogs/popoto-examples/tree/master/taxonomy)
