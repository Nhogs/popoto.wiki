With Popoto you can customize the display of the taxonomy panel

```js
 popoto.provider.taxonomy.Provider = {}
```

All taxonomy configuration are listed below:

* [getTextValue](#get-text-value)
* [getCSSClass](#get-css-class)

### Get text value

Function used to return the text representation of a taxonomy.

The default behavior is to return the label without changes.

```js
"getTextValue": function (label) {
    return label;
}
```

### Get CSS class

```js
"getCSSClass": function (label, element) {
    var labelAsCSSName = label.replace(/[^0-9a-z\-_]/gi, '');

    var cssClass = "ppt-taxo__" + element;

    return cssClass + " " + labelAsCSSName;
}