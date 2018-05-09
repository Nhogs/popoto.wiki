The query components display a text or Cypher representation of the graphical query.

## Cypher viewer

<p align="center">
  <img src ="img/query/cypher-viewer/cypher-viewer.png" />
</p>

The Cypher viewer will be generated in the container having this id:
```js
popoto.cypherviewer.containerId = "popoto-cypher";
```

## Query viewer

<p align="center">
  <img src ="img/query/query-viewer/query-viewer.png" />
</p>

The Query viewer will be generated in the container having this id:
```js
popoto.queryviewer.containerId = "popoto-query";
```

The labels can be customized with these properties:
```js
popoto.queryviewer.QUERY_STARTER = "I'm looking for";
popoto.queryviewer.CHOOSE_LABEL = "choose";
```
