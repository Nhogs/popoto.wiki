[Popoto.js](https://github.com/Nhogs/popoto) is a JavaScript library built with [D3.js](https://d3js.org) designed to create interactive and customizable visual query builder for [Neo4j](https://neo4j.com) graph databases.

The graph queries are translated into Cypher and run on the database. Popoto also helps to display and customize the results.

An application is composed of various components, each one can be included independently anywhere in a web application.
It just need to be bound to a container ID in an HTML page and the content will be generated automatically.

A common example application contains the following components: 

<p align="center">
  <img src ="img/main-eclate.png" />
</p>

<table width="100%">
    <tr valign="middle">
        <td width="50px" align="center"><a href="Graph"><img src="img/count/1.png"></a></td>
        <td width="*"><a href="Graph"><b>Graph</b></a> component is an interactive interface designed to build queries for non technical users, the graph is made of selectable nodes connected to each other by links.</td>
    </tr>
    <tr valign="middle">
        <td  width="50px" align="center"><a href="Toolbar"><img src="img/count/2.png"></a></td>
        <td width="*"><a href="Toolbar"><b>Toolbar</b></a> is a list of actions available in the graph container.</td>
    </tr>
    <tr valign="middle">
        <td width="50px" align="center"><a href="Taxonomy"><img src="img/count/3.png"></a></td>
        <td width="*"><a href="Taxonomy"><b>Taxonomy</b></a> container contains the list of searchable labels in the database.</td>
    </tr>
    <tr valign="middle">
        <td width="50px" align="center"><a href="Query"><img src="img/count/4.png"></a></td>
        <td width="*"><a href="Query"><b>Query</b></a> viewers container shows different representation of the corresponding query defined in the Graph component.</td>
    </tr>
    <tr valign="middle">
        <td width="50px" align="center"><a href="Result"><img src="img/count/5.png"></a></td>
        <td width="*"><a href="Result"><b>Result</b></a> container displays the results matching the graph query.</td>
    </tr>
</table>

See the list of [Basic-action](Basic-action) available in Graph.

## Install
For NPM, `npm install popoto` For Yarn, `yarn add popoto`.

[![NPM](https://nodei.co/npm/popoto.png?compact=true)](https://www.npmjs.com/package/popoto)

You can also load directly from [unpkg](https://unpkg.com/popoto/)
Example:
```html
<!-- Add default CSS reference -->
<link rel="stylesheet" href="https://unpkg.com/popoto/dist/popoto.min.css">
```

```html
<!-- Add Popoto script reference, will default to popoto.min.js -->
<script src="https://unpkg.com/popoto"></script>
```

For source version:
```html
<!-- Add Popoto script reference -->
<script src="https://unpkg.com/popoto/dist/popoto.js"></script>
```

See a detailed example page in [Getting started](Getting-started).
