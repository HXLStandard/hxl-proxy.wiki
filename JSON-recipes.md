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

Property | Required | Description | Example
--- | --- | --- | ---
filter | yes | The filter type | "add_columns"
specs | yes | A specification or list of specifications in the format _header:tagspec_ | "Country#country+code"
before | no | If true, place the new column at the left rather than right of existing columns | True

### [[Append datasets filter]]

Property | Required | Description | Example
--- | --- | --- | ---
filter | yes | The filter type | always "append"
append_source | yes | The URL (or [[JSON spec]]) for the dataset to append | "http://example.org/data.csv"
add_columns | no |If true, include columns that are in the _append_source_ but not the original | True
queries | no |A [[row query|Row queries]] or list of row queries to filter rows added from the _append_source_ | "date>2010"


### Cache filter

_This filter caches the complete dataset for repeated processing. Not generally used inside the HXL proxy._

Property | Required | Description | Example
--- | --- | --- | ---
filter | yes | The filter type | Always "cache"


### [[Clean data filter]]

Property | Required | Description | Example
--- | --- | --- | ---
filter | yes | The filter type | Always "clean_data"
whitespace | no | [[Tag patterns]] for columns that will have whitespace normalised (list of strings, or single string with patterns comma-separated). | "org+name" 
upper | no | Tag patterns for columns that will be converted to all upper case. | "adm1+code,adm2+code"
lower | no | Tag patterns for columns that will be converted to all lower case. | ["sector+code", "subsector+code"]
date | no | Tag patterns for columns that will have dates normalised. | "date"
number | no | Tag patterns for columns that will have numbers normalised. | "inneed,affected,population"
queries | no | A [[row query|Row queries]] or list of row queries to filter rows that will be cleaned. | "sector=wash"


### [[Count rows filter]]

Property | Required | Description | Example
--- | --- | --- | ---
filter | yes | The filter type | Always "count"
patterns | yes | [[Tag patterns]] for the rows to count (list, or single string with patterns comma-separated). | "adm1,org"
aggregate_pattern | no | Tag pattern for a column to aggregate (sum, max, min, average). | "affected"
count_spec | no | Hashtag (and attributes) for the count column, instead of _#meta+count_ | "#affected+total"
queries | no | A [[row query|Row queries]] or list of row queries to filter rows that will be counted (ignore any that don't match at least one query). | "sector=wash"

### [[Deduplicate rows filter]]

Property | Required | Description | Example
--- | --- | --- | ---
filter | yes | The filter type | Always "dedup"
patterns | no | [[Tag patterns]] for the columns to consider for deduplication (if omitted, consider all columns). | "org,country,adm1,sector"
queries | no | A [[row query|Row queries]] or list of row queries to filter rows that will be ignored during deduplication. | "sector=wash"

### [[Explode data filter]]

Property | Required | Description | Example
--- | --- | --- | ---
filter | yes | The filter type | Always "explode"
header_attribute | no | The attribute to add for the former header (instead of "+header"). | "age"
value_attribute | no | The attribute to add for the former dataset value (instead of "+value"). | "total"


### [[Merge columns filter]]

Property | Required | Description | Example
--- | --- | --- | ---
filter | yes | The filter type | Always "merge_data"
merge_source | yes | The URL (or [[JSON spec]]) for the dataset to from which to merge extra columns. | "http://example.org/data.csv"
keys | yes | [[Tag patterns]] for the columns to use as shared keys between the two datasets. | "adm1+code,adm2+code"
tags | yes | [[Tag patterns]] matching the columns that will be copied over from the _merge_source._ | "affected,population"
replace | no | If True, attempt to replace existing columns in the source dataset, instead of adding new ones. | False
overwrite | no | If True (and _replace_ is also True), overwrite fields in the source dataset even when there's already a value in them (otherwise, write only when the field is empty). | True
queries | no | A [[row query|Row queries]] or list of row queries to filter rows that considered from the _merge_source._ | "sector=wash"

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