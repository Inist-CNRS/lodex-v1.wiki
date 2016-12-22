[Operators](https://github.com/Inist-CNRS/lodex/tree/master/app/operators) are map/reduce MongoDB functions

## catalog
## count
Count distinct fieldname in the dataset. Default value of fieldname is _wid.

Example : http://lodex-films-1.dpi.inist.fr/data/$count?field=_id

## distinct
List all distinct value of field name with the count of documents contains the value.
 
Example : http://lodex-films.dpi.inist.fr/data/$distinct?field=_content.json.year

# graph
# groupby
# keys
# labelize
# max
# merge
# stats
# total
# ventilate