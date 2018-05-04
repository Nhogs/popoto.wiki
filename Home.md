[Popoto.js](https://github.com/Nhogs/popoto) is a JavaScript library built with [D3.js](https://d3js.org) designed to create interactive and customizable visual query builder for [Neo4j](https://neo4j.com) graph databases.

The graph queries generates Cypher queries run on the database. The returned results can also be displayed and customized.

Popoto is composed of components and can be included independently anywhere in your web application. It just need to be bound to a container ID in your page and the content will be generated automatically.

<p align="center">
  <img src ="img/main-eclate.png" />
</p>

<table>
    <tr valign="middle">
        <td width="100px"><a href="Graph"><img width="20" src="img/count/1.png"></a><a href="Graph">Graph</a></td>
        <td width="*">The Graph component is an interactive and visual interface designed to build cypher query for non technical users, the graph is made of selectable nodes connected to each other by links.</td>
    </tr>
    <tr valign="middle">
        <td><a href="Toolbar"><img width="20" src="img/count/2.png"> Toolbar</a></td>
        <td width="*">The Toolbar is a list of customizable actions available in the graph container.</td>
    </tr>
    <tr valign="middle">
        <td><a href="Toolbar"><img width="20" src="img/count/3.png"> Toolbar</a></td>
        <td width="*"></td>
    </tr>
    <tr valign="middle">
        <td><a href="Toolbar"><img width="20" src="img/count/4.png"> Toolbar</a></td>
        <td width="*"></td>
    </tr>
    <tr valign="middle" align="center">
        <td><a href="Result"><p><img width="20" src="img/count/5.png"></p><p>Result</p></a></td>
        <td width="*">The Result container displays the results matching the graph query.</td>
    </tr>
</table>

1. [Graph](Graph)
   * The Graph component is an interactive and visual interface designed to build cypher query for non technical users, the graph is made of selectable nodes connected to each other by links.
2. [Toolbar](Toolbar)
   * The Toolbar is a list of customizable actions available in the graph container.
3. [Taxonomy](Taxonomy)
   * The Taxonomy container contains the list of searchable labels in the database.
4. [Query](Query)
   * The Query container shows a representation of the query matching the graph query.
