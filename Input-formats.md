Lodex will accept all text files  and some binary files format to load data.
The only obligation is to be able to identify "areas" containing the resources to be loaded. (Each Line, Group of lines, etc.)

Once data is loaded, the goal is to try to split each line on fields. Basicly, all fields will be detected by a separator.

For security reasons the prototype restricts loading to a few mimetype (see. [Input accepted extension](https://github.com/Inist-CNRS/lodex/blob/v1.0.12/config.js#L27-L37))

To prepare data before the insertion in the database, the prototype use a chain of "[Statements](https://github.com/Inist-CNRS/lodex/tree/v1.0.12/app/loaders)" that react on basic [pattern matching](https://github.com/Inist-CNRS/lodex/blob/v1.0.12/config.js#L60-L107) on the file extension.

To insert data in MongoDB, the prototype "diverts" the use of [MongoDB Package Loader](https://github.com/castorjs/castor-load) by sending a non persistent file through an internal URL. The main advantage of this loader is that it enables the load of many file formats by creating any number of [plugins](https://github.com/castorjs?q=castor-load-).

File type is specified/detected by the extension of the file, following the [`loaders` configuration](https://github.com/Inist-CNRS/lodex/blob/v1.0.12/config.js#L60-L107).

# xls

Extract line and column from the first sheet of an Excel file

References :

 - [XLS Loader](https://github.com/castorjs/castor-load-excel/blob/master/index.js)



# tsv or csv

One resource by line with fields separator.

References :
 - [CSV String](https://www.npmjs.com/package/csv-string)
 - [CSV Loader](https://github.com/castorjs/castor-load-csv)

# jsonld

Should be an array

# JBX

Internal format, that provide JSON streaming import/export without JSON Parsing.

References :
 - [JBX Loader](https://github.com/Inist-CNRS/lodex/blob/v1.0.12/app/loaders/jdx.js)

# N-Quads or N-Triples nq | nt

Warning : one resource corresponding to lines with the same subject (first column)


References :
 - [NQ Loader](https://github.com/castorjs/castor-load-nq/blob/master/index.js)

# xml

Import XML means to extract a XML fragment for each resource. So it needs an XPath Expression to cut the file in resources. See [XML Splitter](https://www.npmjs.com/package/xml-splitter) package for more information.

