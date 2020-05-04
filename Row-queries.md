The HXL Proxy's [[filters|Recipe page#Filters]] uses **row queries** to select (or skip) certain rows in a dataset. They are most common in the [[Select rows filter]], but can also appear to control where other filters apply. Here is a sample query:

```
org+name=unicef
```

This query selects every row where the value "unicef" (case-insensitive) appears in a column that matches the tag pattern "org+name" (note that the tag pattern omits the initial '#' &mdash; it is optional in queries and most other places that tag patterns appear.)  

In place of a literal value on the right, you can also use a [[row formula|row formulas]]. For example, this row query will select every row where the value of the _#targeted_ column is less than half the value of the _#affected_ column:

```
#targeted < {{ #affected / 2 }}
```

## Operators

The following operators are available:


Operator | Description | Example
--- | --- | ---
= | The value appears in a column matching the tag pattern. | org+name=unicef
!= | The value does not appear in a column matching the tag pattern. | status+code!=completed
\< | The content of the column is numerically or lexically less than the value provided. | targeted\<300
\<= | The content of the column is numerically or lexically less than or equal to the value provided. | population+f\<=20000
\> | The content of the column is numerically or lexically great than the value provided. | population+f\>;20000
\>= | The content of the column is numerically or lexically great than or equal to the value provided. | contact+name\>=m
~ | The content of the column matches the [regular expression](https://docs.python.org/2/howto/regex.html) provided. | activity.name~vaccination
!~ | The content of the column does _not_ match the regular expression provided. | status!~^(planned\|completed)$
is | The content matches a condition. Currently available conditions are "empty", "not empty", "number", "not number", "date", "not date", "min", "not min", "max", and "not max". | #date+year is max

## Notes

* Matching is always case-insensitive: _org=UNICEF_ and _org=unicef_ will match the same rows.
* The leading _#_ is optional in the tag pattern: _org=red cross_ and _#org=red cross_ will match the same rows.
* Strings are always complete matches; [regular expressions](https://docs.python.org/2/howto/regex.html) can match just part of the content (use "^" and "$" to constrain to a full match).
* Leading and trailing whitespace is always removed, and remaining whitespace, normalised, before matching.
* If both values can be converted to numbers, row queries will use numeric comparison instead of string comparison
* Row queries will use the #date hashtag to trigger special handling for dates
* Note that "is (not) min" and "is (not) max" force the whole dataset to be cached at that point in the processing chain, so could slow down processing for very large datasets.