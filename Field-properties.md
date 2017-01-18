All fields are calculated on the fly, unless they are published. To do this, the JSON structure is interpreted as a JBJ stylesheet with the inject [method](https://github.com/Inist-CNRS/node-jbj#injectstylesheet--object-input--mixed-callback--function--none). So the content of each field is computed by the crossing (the association) of the mongoDB document structure and the JBJ code.

Code source references :
 * [JBJ - playground](http://inist-cnrs.github.io/jbj-playground/)
 * [All JBJ extensions](https://github.com/Inist-CNRS?q=node-jbj-)
 * [JBJ core package documentation](https://github.com/Inist-CNRS/node-jbj)
 * [JBJ Dojo](http://inist-cnrs.github.io/jbj-playground/dojo/1.html#/) (French)


# Required properties :

## “label”
a free title for the field

## “scheme”
The URI of a property (maybe found on the LoV with the search API http://lov.okfn.org/dataset/lov/api#searchVocabsv2)

## “type”
The URI of an XML Schema type (string, boolean, decimal, float, double, duration, dateTime, time, date, ...)

> Note of @parmentf: I don't think this field is still required!

## “content”
The content of the field

## "cover"
There are 3 levels of cover:
 * `dataset` :  the field is shared by all dataset resources
 * `collection` :  the field is present in all dataset resources
 * `document` :  the field exists only in just one resource


# Optional properties :

## "format"
choose a display format (see [resource format](Resource-field-formats))

## "formatOptions"
Object that specifies particular options for the display format

## "displayAreas"
_(Could be improved)_

indicates if the field should be displayed in a dedicated area, by specifying a `true` or `false` for value for the name of the area.

Example (here, the field will not be displayed in the `facet` area, but will be in the `table` area):

```json
   "c1": {
      "label": "Nom de la catégorie",
      "scheme": "http://purl.org/dc/terms/title",
      "type": "https://www.w3.org/TR/xmlschema-2/#string",
      "format": "raw",
      "lang": "en",
      "displayAreas": {
        "facet": false,
        "table": true
      },
      "content<": {
        "get": "_content.json.Titre"
      }
    },
```

## “settings”
_(Could be improved)_

Directives (ex: 'noindex', 'private', etc. ) to configure the search engine, the storage engine. It’s like the HTML meta tag “robots”

> Note of @parmentf: `noindex` was still a property, last time I used it in `wos-category`).

## "complete"
_(Could be renamed)_

A field identifier that indicates that this field completes or specifies another field.

Example : 

```json
"c11": {
			"complete" : "c10",
			"label": "IMDB contributor rating",
			"scheme": "http://purl.org/dc/terms/source",
			"type": "https://www.w3.org/TR/xmlschema-2/#string",
			"format" : "raw",
			"content": "IMdb"
		},
```

## "composedOf"
_(Could be renamed)_

An array of field identifiers indicating that this field is composed by the calculation(?) of all the fields specified in the array

Example :

```json
"c6": {
			"composedOf" : ["c7", "c8"],
			"label" : "Director",
			"scheme" : "http://purl.org/ontology/bibo/director",
			"type" : "https://www.w3.org/TR/xmlschema-2/#string",
			"displayAreas" : {
				"facet" : true,
				"table" : true
			},
			"content<": {
				"join": " ",
				"prepend" : "Mr. "
			}
		},
```
## "position"
_(Could be improved and renamed)_

Indicate the position of the field in the list

