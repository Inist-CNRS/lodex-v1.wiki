[Operators](https://github.com/Inist-CNRS/lodex/tree/master/app/operators) are map/reduce MongoDB functions

## catalog
...
## count
Count distinct fieldname occurrences in the dataset. Default value of fieldname is _wid.

Often used to count the number of documents in a corpus (using the `_wid` identifier, which is always present in the records).

Example : http://lodex-films-1.dpi.inist.fr/data/$count?field=_id

Resulting in

```json
[
  {
    "_id": "_id",
    "value": 29
  }
]
```

## distinct
List all distinct values of field name with the count of documents containing the value.

Example : http://lodex-films.dpi.inist.fr/data/$distinct?field=_content.json.year

Resulting in

```json
[
  {
    "_id": "1968",
    "value": 1
  },
  {
    "_id": "1976",
    "value": 1
  },
  ...
  {
    "_id": "2013",
    "value": 2
  },
  {
    "_id": "2014",
    "value": 2
  }
]
```

## graph
List the wigheted links between all values of one or several fields (it's a non-directed, weighted link).
The weight is the number of times two fields' value appeaar in the same document.

Ex: graph of theme co-occurrences

http://lodex-films-1.dpi.inist.fr/$graph?field=_columns.c4.content

Resulting in

```json
[
{"_id":"[{\"_columns.c4.content\":\"Alec Guinness\"},{\"_columns.c4.content\":\"Anthony Daniels\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Alec Guinness\"},{\"_columns.c4.content\":\"Carrie Fisher\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Alec Guinness\"},{\"_columns.c4.content\":\"David Prowse\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Alec Guinness\"},{\"_columns.c4.content\":\"Harrison Ford\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Alec Guinness\"},{\"_columns.c4.content\":\"Kenny Baker\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Alec Guinness\"},{\"_columns.c4.content\":\"Mark Hamill\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Alec Guinness\"},{\"_columns.c4.content\":\"Peter Cushing\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Alec Guinness\"},{\"_columns.c4.content\":\"Peter Mayhew\"}]","value":1},
...
{"_id":"[{\"_columns.c4.content\":\"Anthony Daniels\"},{\"_columns.c4.content\":\"Carrie Fisher\"}]","value":3},
{"_id":"[{\"_columns.c4.content\":\"Anthony Daniels\"},{\"_columns.c4.content\":\"David Prowse\"}]","value":3},
{"_id":"[{\"_columns.c4.content\":\"Anthony Daniels\"},{\"_columns.c4.content\":\"Frank Oz\"}]","value":2},
{"_id":"[{\"_columns.c4.content\":\"Anthony Daniels\"},{\"_columns.c4.content\":\"Harrison Ford\"}]","value":3},
{"_id":"[{\"_columns.c4.content\":\"Anthony Daniels\"},{\"_columns.c4.content\":\"Kenny Baker\"}]","value":3},
{"_id":"[{\"_columns.c4.content\":\"Anthony Daniels\"},{\"_columns.c4.content\":\"Mark Hamill\"}]","value":3},
{"_id":"[{\"_columns.c4.content\":\"Anthony Daniels\"},{\"_columns.c4.content\":\"Peter Cushing\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Anthony Daniels\"},{\"_columns.c4.content\":\"Peter Mayhew\"}]","value":3},
...
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Burt Young\"}]","value":2},
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Carl Weathers\"}]","value":2},
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Frank Stallone\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Hulk Hogan\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Mister T.\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Stu Nahan\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Sylvester Stallone\"}]","value":2},
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Talia Shire\"}]","value":2},
{"_id":"[{\"_columns.c4.content\":\"Burgess Meredith\"},{\"_columns.c4.content\":\"Tony Burton\"}]","value":2},
...
{"_id":"[{\"_columns.c4.content\":\"Mark Hamill\"},{\"_columns.c4.content\":\"Peter Cushing\"}]","value":1},
{"_id":"[{\"_columns.c4.content\":\"Mark Hamill\"},{\"_columns.c4.content\":\"Peter Mayhew\"}]","value":3},
...
]
```

## groupby
...
## keys
...
## labelize
...
## max
...
## merge
...
## stats
...
## total

Apply the `+` operator to all the occurrences of the specified field.

> **Warning**: if the field has a string format, `+` will only concatenate the strings, not add the numbers they may contain.


## ventilate
...