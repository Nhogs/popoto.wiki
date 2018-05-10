The following list details the basic actions available in the graph to create a query:

* [Select value](#select-value)
* [Remove selection](#remove-selection)
* [Add relation](#add-relation)
* [Delete relation](#delete-relation)
* [Create And constraints](#and)
* [Create Or constraints](#or)
* [Negate a node](#not)
* [Next value](#next-value)

## Select value

To select a value, click on a node and select the desired value.

<p align="center"><img src ="img/graph-action/img/basic-query.png"/></p>
<p align="center">:arrow_down:</p>              
<p align="center"><img src ="img/graph-action/gif/select-value.gif"/></p>
<p align="center">:arrow_down:</p>
<p align="center"><img src ="img/graph-action/img/value-selected-query.png" /></p>


## Remove selection

To remove a selection **RIGHT CLICK** on the node containing the desired value. If the node contains multiple value the last one will be removed first.

<p align="center"><img src ="img/graph-action/img/value-selected-query.png" /></p>
<p align="center">:arrow_down:</p>
<p align="center"><img src ="img/graph-action/gif/remove-selection.gif" /></p>
<p align="center">:arrow_down:</p>
<p align="center"><img src ="img/graph-action/img/basic-query.png" /></p>


## Add relation

To add relations on a node, click on the desired relation around the node.

<img src ="img/graph-action/gif/add-relation.gif" />

## Delete relation

To delete a relation click on the link corresponding to the relation. If the node contains additional relation the full branch is removed.

<img src ="img/graph-action/gif/delete-relation.gif" />

## And

To perform a AND between values, add several relations and choose the value for each relation added.

<img src ="img/graph-action/gif/and.gif" />

## Or

To perform a OR between values, add several value on the same node.

<img src ="img/graph-action/gif/or.gif" />


<img src ="img/graph-action/img/basic-query.png" />
<p align="center">↓</p>   
<img src ="img/graph-action/img/or-query-1.png" />
<p align="center">↓</p>   
<img src ="img/graph-action/img/or-query-2.png" />

## Not

To perform a NOT on a value or a relation, use **CTRL** + **Click** on the desired node, if one or more value is selected the negation will target the value, if no value is selected it will filter all node having the relation. Use **CTRL** + **Click** again on the node to cancel the negation.

<img src ="img/graph-action/gif/not.gif" />


<img src ="img/graph-action/img/basic-query.png" />
<p align="center">↓</p>   
<img src ="img/graph-action/img/not-query.png" />

## Next value

To navigate into the values, click on the arrow to show next/previous value page.

<img src ="img/graph-action/gif/next-value-page.gif" />