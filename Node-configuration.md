With Popoto you can customize the display of each specific node.

The node providers defines all the functions and properties used to generate nodes on graph or viewers. This provider must contain an entry for each node labels and can be overridden to customize node rendering.

```js
 popoto.provider.node.Provider = {}
```

If some functions or properties are not set in **popoto.provider.node.Provider**, the rendering used the default node configuration.

To add configuration you must first define the target type of the configuration, to apply the configuration for all node of that type.

To do that, wrap your configuration into an javascript object with as name the label of the desired type.

For example if we want to customize all **Person** nodes write:

```js
popoto.provider.node.Provider = {
    "Person": {}
}
```

Now we can add all the desired configuration for the Person Node

All configuration are listed below:

##  Label specific parameters
These attributes are specific to a node label and will be used for
every node having this label.

* [isSearchable](#Is searchable)
* [autoExpandRelations](#Auto expand relations)

### Is searchable

Defines whether this label can be used as root element of the graph
query builder.
This property is also used to determine whether the label can be
displayed in the taxonomy filter.

```js
"isSearchable": true
```

### Auto expand relations

Defines whether this label will automatically expend its relations
when displayed on graph.
If set to true, once displayed additional request will be sent on
the database to retrieve its relations.

```js
"autoExpandRelations": false
```

### isAutoLoadValue

Defines whether this label will automatically load its available
data displayed on graph.
If set to true, once displayed additional request will be sent on
the database to retrieve its possible values.

```js
"isAutoLoadValue": false
```

### isSearchable



```js
"isSearchable": true
```

### isSearchable



```js
"isSearchable": true
```

### isSearchable



```js
"isSearchable": true
```

### isSearchable



```js
"isSearchable": true
```