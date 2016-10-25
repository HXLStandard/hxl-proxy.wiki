Advanced users can pass a full recipe to the HXL Proxy as a URL-encoded JSON specification via the _&recipe_ HTTP parameter. A recipe is simply a JSON list of filters, like this:

```
[
    {
        filter: 'with_rows',
        queries: ['org=unicef']
    },
    {
        filter: 'count',
        tags: 'adm1+name'
    }
]
```

## Filter properties

Every filter specification includes a property _filter_ set to a short name for the filter (e.g. "count"). The other properties, if any, depend on the filter type.

### [[Add column filter]]

Property | Description | Example
--- | --- | ---
filter | The filter type | "add_columns"
specs | A specification or list of specifications in the format _header:tagspec_ | "Country#country+code"
before | If true, place the new column at the left rather than right of existing columns | True

### [[Append datasets filter]]

Property | Description | Example
--- | --- | ---
filter | The filter type | always "append"
append_source | The URL (or [[JSON spec]]) for the dataset to append | "http://example.org/data.csv"
add_columns | If true, include columns that are in the _append_source_ but not the original | True
queries | A [[row query|Row queries]] or list of row queries to filter rows added from the _append_source_ | "date>2010"


### Cache filter

_This filter caches the complete dataset for repeated processing. Not generally used inside the HXL proxy._

Property | Description | Example
--- | --- | ---
filter | The filter type | Always "cache"


### [[Clean data filter]]

Property | Description | Example
--- | --- | ---
filter | The filter type | Always "clean_data"
whitespace | [[Tag patterns]] for columns that will have whitespace normalised (list of strings, or single string with patterns comma-separated). | "org+name" 
upper | Tag patterns for columns that will be converted to all upper case. | "adm1+code,adm2+code"
lower | Tag patterns for columns that will be converted to all lower case. | ["sector+code", "subsector+code"]
date | Tag patterns for columns that will have dates normalised. | "date"
number | Tag patterns for columns that will have numbers normalised. | "inneed,affected,population"
queries | A [[row query|Row queries]] or list of row queries to filter rows that will be cleaned. | "sector=wash"


### count filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "count"


### dedup filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "dedup"


### explode filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "explode"


### merge_data filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "merge_data"


### rename_columns filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "rename_columns"


### replace_data filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "replace_data"


### replace_data_map filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "replace_data_map"


### sort filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "sort"


### with_columns filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "with_columns"


### with_rows filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "with_rows"


### without_columns filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "without_columns"


### without_rows filter

Property | Description | Example
--- | --- | ---
filter | The filter type | "without_rows"