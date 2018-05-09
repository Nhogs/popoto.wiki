The Taxonomy container is generated from the [node configuration](Node-configuration) and display all the searchable labels.
The labels can be displayed hierarchically if `parent` and `children` properties are defined in [node configuration](Node-configuration).

<p align="center">
  <img src ="img/taxonomy/taxonomy.png" />
</p>

It will be generated in the container having this id:
```js
taxonomy.containerId = "popoto-taxonomy";
```

See [taxonomy example](https://github.com/Nhogs/popoto-examples/tree/master/taxonomy) for details.