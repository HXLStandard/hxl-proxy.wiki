_(Not yet updated for the major [[changes]] in version 1.0. New documentation coming soon.)_

<img src="http://www.clipular.com/c/6479225918062592.png?k=eYrS19ZXKkgJwboEdTQLNA787a4" alt="Count rows filter form." width="300" align="right"/>
The **Count rows filter** aggregates data using one or more columns, counting the number of unique values across the columns, and optionally providing a sum, average, minimum, and maximum value for a related numeric column. 

This filter performs a similar function to a [pivot table](https://en.wikipedia.org/wiki/Pivot_table) in a spreadsheet. It is one of the most commonly-used filters in the HXL Proxy.

## Options

**Count values for these hashtags:** a comma-separated list of [[Tag patterns]] to count (leading "#" is optional). For example, "org+name" will count the number of times each organisation name appears, while "org,sector" will count the unique combinations of organisations and sectors/clusters.

**Name and hashtag for count column:** by default, the column containing the generated counts will have the HXL hashtag _#meta+count_ — you can choose a different hashtag (and attributes) here, to avoid adding a separate [[Rename column]] filter later.

**Optionally include aggregated values for this tag pattern:** while counting, you can also optionally track the sum, minimum, maximum, and average value for a numeric column for each unique combination counted. For example, "affected+refugee" will aggregate the number of refugees into columns with the hashtags _#meta+sum,_ _#meta+min,_ _#meta+max,_ and _#meta+average_ (mean).

**Count only rows that match this query:** here you may enter a [[Row query|Row queries]] to restrict the rows counted. For example, if you want to count rows only in the WASH sector, you can use "sector+name=wash".

## Typical use cases

You can use this filter to create counts for mapping or graphing (e.g. counting the number of activities in a 3W report).

You can use this filter to anonymise data by aggregating it (e.g. starting with a survey of individuals, and aggregating by district or prefecture).

You can use this filter for quality control (e.g. counting the number of times each organisation name appears, and looking for obvious misspellings).

## Example

### Input data

(Usually the input dataset would be much larger.)

\#org | \#sector | \#adm1+name | \#adm1+code | \#targeted
--- | --- | --- | --- | ---
UNICEF | Education | Coast | X001 | 5000
Save the Children | Education | Plains | X002 | 300
IOM | CCCM | Coast | X001 | 1500
UNICEF | Protection | Plains | X002 | 8000

### Aggregated data

Counting "org":

\#org | #meta+count
--- | ---
IOM | 1
Save the Children | 1
UNICEF | 2

Counting "org,sector":

\#org | \#sector | \#meta+count
--- | --- | ---
IOM | CCCM | 1
Save the Children | Education | 1
UNICEF | Education | 1
UNICEF | Protection | 1

Counting "adm1+name" and aggregating "targeted":

\#adm1+name | \#meta+count | \#meta+sum | \#meta+min | \#meta+max | \#meta+average
--- | --- | --- | --- | --- | ---
Coast | 2 | 6500 | 1500 | 5000 | 3250
Plains | 2 | 8300 | 300 | 8000 | 4150


