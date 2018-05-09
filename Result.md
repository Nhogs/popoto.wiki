The result container display your popoto search results

<p align="center">
  <img src ="img/result/result.png" />
</p>

```js
result.containerId = "popoto-results";

popoto<result.RESULTS_PAGE_SIZE = 10;

/**
 * Register a listener to the result count event.
 * This listener will be called on evry result change with total result count.
 */
result.onTotalResultCount = function (listener) {
    result.resultCountListeners.push(listener);
};

result.onResultReceived = function (listener) {
    result.resultListeners.push(listener);
};

result.onGraphResultReceived = function (listener) {
    result.graphResultListeners.push(listener);
};

```