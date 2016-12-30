# Stream

```
                                +---------------+     #1  #2  #3
            +   +   +   +       |               |     +   +   +
INPUT       |   |   |   |       |               |     |   |   |
            |   |   |   |       |               |     |   |   |
   +--------------------------> |    MongoDB    | +------------------------>
            |   |   |   |       |               |     |   |   |
            |   |   |   |       |               |     |   |   |        OUTPUT
            |   |   |   |       |               |     |   |   |
            +   +   +   +       +---------------+     +   +   +
          #1   #2  #3  #4
```



API works the same way for small or huge datasets (Scalable)

API can be improved by adding some small functions in the input or output workflow. It's a easy way to to support new format in input or output. (Extensible)

To load data, the prototype use [castor-load](https://github.com/castorjs/castor-load) package. This package support back pressure and can split a stream in many streams. 
To download, the prototype use [event-stream](https://github.com/dominictarr/event-stream), It's compatible to MongoDB stream, but somes tests shows that this package it's unable to scale with veray huge data stream. 

Note: [streaming](https://github.com/chbrown/streaming) has tested. It supports a very huge data stream, but the source code does not correspond with the  documentation...


# Query & set 

API only allow to query documents and to update just one document

- To select one or more documents in a dataset, API using standard MongodB syntax through URL by a advanced serialization that enable to conserve type of data.

- Updating one document works like querying by use the standard mongodb syntax.

- To transform or change more than one document, API imposes to use the Export/Import mechanics with the streaming support.

# Map/Reduce

API use MongoDB Map/reduce capacity through URL by using an operator keyword with some parameters. An operator representing the association of map function, reduce function and finalize function- Storing strategy

# Store
API try to store a lot of information in each document: 
 - various representations of the document (raw, CSV, JSON)
 - history of the change by computed a JSON patch before save a new version
 - Errors and loading information
 
 