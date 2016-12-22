All fields are calculated on the fly, unless they are published. To do this, the JSON structure is interpreted as a JBJ stylesheet with the inject [method](https://github.com/Inist-CNRS/node-jbj#injectstylesheet--object-input--mixed-callback--function--none). So the content of each field is computed by the crossing (the association) of the mongoDB document structure and the JBJ code.

Code source references :
 * [JBJ - playground](http://inist-cnrs.github.io/jbj-playground/)
 * [All JBJ extensions](https://github.com/Inist-CNRS?q=node-jbj-)
 * [JBJ core package documentation](https://github.com/Inist-CNRS/node-jbj)


Required characteristics :
“label”
> a free title for the field
“scheme”
> the URI of a property (maybe found on the LoV with the search API http://lov.okfn.org/dataset/lov/api#searchVocabsv2)
“type”
the URI of an XML Schema type (string, boolean, decimal, float, double, duration, dateTime, time, date, ...)
“content”
> the content of the field
"cover" (Could be  improved andor renamed)
> dataset :  the field is shared by all dataset resources
> collection :  the field is present in all dataset resources
> document :  the field exists only in just one resource


Optional characteristics :
"format"
> choose an display format (see output resource format)
"formatOptions"
> Specifies particular options fr the display format
"displayAreas" (Could be improved)
> indicates if the field should be displayed in a dedicated area
“settings” (Could be improved)
> Directives (ex: 'noindex', 'private', etc. ) to configure the search engine, the storage engine. It’s like the HTML meta tag “robots”
"complete" (Could be renamed)
> A field identifier that indicates that this field completes or specifies another field
"composedOf" (Could be renamed)
> An array of field identifiers indicates that this field is composed by the calculation of all the fields specified in the array
"position" (Could be improved and renamed)
> Indicate the position of the field in the list


Code source references :
Exhaustive example for all field types
