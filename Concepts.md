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



The API works the same way for small or huge datasets (Scalable).

The API can be improved by adding some small functions in the input or output workflow. It's an easy way to support new format in input or output. (Extensible)

To load data, the prototype uses [castor-load](https://github.com/castorjs/castor-load) package. This package supports back pressure and can split a stream in many streams.

To download data, the prototype uses [event-stream](https://github.com/dominictarr/event-stream). It's compatible with MongoDB stream, but some tests show that this package is unable to scale with very huge data streams.

Note: [streaming](https://github.com/chbrown/streaming) has been tested. It supports a very huge data stream, but the source code does not match the documentation...


# Query & set

The API only allows to query documents and to update just one document

- To select one or more documents in a dataset, API using standard MongodB syntax through URL by an advanced serialization that enables to conserve type of data.

- Updating one document works like querying by using the standard mongodb syntax.

- To transform or change more than one document, the API imposes to use the Export/Import mechanics with the streaming support.

# Map/Reduce

The API uses MongoDB Map/reduce capacity through URL by using an operator keyword with some parameters. An operator representing the association of map function, reduce function and finalize function- Storing strategy

# Store
The API tries to store a lot of information in each document:
 - various representations of the document (raw, CSV, JSON)
 - history of the changes by computing a JSON patch before saving a new version
 - Errors and loading information

