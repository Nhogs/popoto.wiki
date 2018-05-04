[Popoto.js](https://github.com/Nhogs/popoto) is a JavaScript library built with [D3.js](https://d3js.org) designed to create interactive and customizable visual query builder for [Neo4j](https://neo4j.com) graph databases.

The graph queries are translated into Cypher and run on the database. Popoto also helps to display and customize the results.

An application is composed of various components, each one can be included independently anywhere in a web application.
It just need to be bound to a container ID in an HTML page and the content will be generated automatically.

A common example application contains the following components: 

<p align="center">
  <img src ="img/main-eclate.png" />
</p>

<table>
    <tr valign="middle" align="center">
        <td><a href="Graph"><img width="20" src="img/count/1.png"><br>Graph</a></td>
        <td width="*">The Graph component is an interactive and visual interface designed to build cypher query for non technical users, the graph is made of selectable nodes connected to each other by links.</td>
    </tr>
    <tr valign="middle" align="center">
        <td><a href="Toolbar"><img width="20" src="img/count/2.png"><br>Toolbar</a></td>
        <td width="*">The Toolbar is a list of customizable actions available in the graph container.</td>
    </tr>
    <tr valign="middle" align="center">
        <td><a href="Taxonomy"><img width="20" src="img/count/3.png"><br>Taxonomy</a></td>
        <td width="*">The Taxonomy container contains the list of searchable labels in the database.</td>
    </tr>
    <tr valign="middle" align="center">
        <td><a href="Query"><img width="20" src="img/count/4.png"><br>Query</a></td>
        <td width="*">The Query container shows a representation of the query matching the graph query.</td>
    </tr>
    <tr valign="middle" align="center">
        <td><a href="Result"><img width="20" src="img/count/5.png"><br>Result</a></td>
        <td width="*">The Result container displays the results matching the graph query.</td>
    </tr>
</table>