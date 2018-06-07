<img src="http://www.clipular.com/posts/4651757041614848?k=fLzuCELA6YLXLr4rB_D0Srndetc" alt="JSONPath filter form" width="300" align="right"/>

The **JSONPath filter** Extracts data from a cell that contains a JSON expression, using a [JSONPath](http://goessner.net/articles/JsonPath/) to select the data. 

The filter will ignore cells that do not contain valid [JSON](https://json.org/) expressions. leaving their original values in place. If a cell contains a valid JSON expression but no matching values, then it will end up empty. If a cell contains multiple matching values, then they will end up as a JSON list.

You can use the _tag pattern_ and _row queries_ options below to be selective about where you apply the filter. An invalid JSONPath expression will cause an error.

## Options

**JSONPath expression:** a [JSONPath](http://goessner.net/articles/JsonPath/) expression identifying the data to extract, e.g. "foo.bar[3]".

**Tag patterns:** a list of [[Tag patterns]] for the columns to consider. If omitted, the filter will apply to all columns.

**Apply only to rows matching this query:** a [[row query|Row queries]] matching the rows to consider. If omitted, the filter will apply to all rows.

## Hints

This filter is often useful in combination with the [[Add column filter]]: you can use the special ``{{#hashtag}}`` notation to duplicate the value of an existing column, then apply different JSON paths to each one.

## Example

Extracting in the #status column using the JSONPath "metadata.status".

### Before

\#org | #sector | #adm1 | #status
--- | --- | --- | ---
UNICEF | WASH | Coast | {"metadata": {"status": "current", "funded": 1}}
UNICEF | Health | Coast | {"metadata": {"status": "current", "funded": 0}}
UNICEF | Health | Coast | {"metadata": {"status": "completed", "funded": 1}}
TdH | WASH |  | {"metadata": {"status": "completed", "funded": 1}}

### After

\#org | #sector | #adm1 | #status
--- | --- | --- | ---
UNICEF | WASH | Coast | current
UNICEF | Health | Coast | current
UNICEF | Health | Coast | completed
TdH | WASH |  | completed

## Use cases

This filter is especially useful for working with spreadsheets which fill in only the first value of a repeated sequence (often displaying merged across multiple rows), as in the above example.