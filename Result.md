The result container display the result matching the graph query.

<p align="center">
  <img src ="img/result/result.png" />
</p>

It is generated in the container having the following Id:
```js
popoto.result.containerId = "popoto-results";
```

The number of result displayed are defined by this property
```js
popoto.result.RESULTS_PAGE_SIZE = 10;
```

It is possible to register a listener to get the total result count.
This listener will be called on every result change with the total result count matching the query.
```js
popoto.result.onTotalResultCount(function (count) {
    // Use total result count here.
});
```

It is also possible to register a listener to get the result list to use them.
This listener will be called on every result change with the total result count matching the query.
```js
popoto.result.onResultReceived(function (results) {
   // Use results here.
});
```