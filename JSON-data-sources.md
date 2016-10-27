_(For developers)_

A **JSON data source** is a JSON encoding for including a separate HXL source URL and transformation recipe inside a higher-level [[JSON recipe|JSON recipes]]. You can use a JSON data source wherever you would include the URL of a HXL dataset.

## Properties

The [JSON](https://en.wikipedia.org/wiki/JSON) representation is an object (dictionary) with the following properties:

Property | Required | Description | Example
--- | --- | --- | ---
input | yes | A [[URL|Special URL handling]] or another embedded source. | http://www.example.org/data.csv
sheet_index | no | The zero-based index of the tab to use in an Excel workbook. | 1
tagger | no | A [[JSON tagger|JSON taggers]] for adding hashtags to a non-HXL source. | ``{"specs": {"Cluster":"#sector", "Organisation": "#org"}}``
recipe | no | A [[JSON recipe|JSON recipes]] for transforming the source. | ``[{"filter": "count", "patterns": "adm1"}]``


## Example

The following [[JSON recipes|JSON recipe]] includes one [[Append datasets filter]] that references the appended dataset directly by URL:

```
[
    {
        "filter": "append",
        "append_source": "http://example.org/data.csv"
    }
] 
```

If we needed to transform (or even [[tag|JSON taggers]]) that dataset before appending it, we could replace the URL with a JSON data spec (in this case, we want to append only the rows that refer to the WASH sector):

```
[
    {
        "filter": "append",
        "append_source": {
            "input": "http://example.org/data.csv",
            "recipe": [
                {
                    "filter": "with_rows",
                    "queries": "sector=wash"
                }
            ]
        }
    }
] 
```
