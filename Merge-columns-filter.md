<img src="http://www.clipular.com/c/5675150888665088.png?k=8k8fYkDgO3Wc_90ffSQ3CIZYBKM" alt="Merge columns filter form" width="300" align="right"/>
The **Merge columns filter** on the [[Recipe page]] allows you to combine columns from multiple datasets. For example, you can take a 3W report and add population data from a different dataset that uses the same geographical codes.

There are two main concepts for merging:

1. _Shared keys:_ the two datasets must have at least one column in common. The filter will use the value(s) in the column(s) to match rows between the two datasets.

2. _Copied values:_ the filter will add values from the second (merge) dataset into the original, either as new columns added to the right side, or as new values in existing columns.

The same value can be copied into multiple rows in the original dataset, as long as the keys match. For example, a province's population in the _merge_ dataset could be copied into 100 rows in a 3W dataset containing activities for that province.

The merge filter is similar to a [SQL "join" command](https://en.wikipedia.org/wiki/Join_(SQL)).

## Options

**URL of merge dataset:** (required) the location of the dataset with new values to be added to the original dataset.

**Tags to copy:** (required) a list of one or more [[tag patterns]] for the columns to pull from the merge dataset into the original one.

**Shared keys:** (required) a list of one or more [[tag patterns]] for the columns that contain values _in common_ between the two datasets for matching rows (e.g. "meta+id" or "org,sector,date").

**Use existing columns where possible:** if checked, the HXL Proxy will use an existing column in the original dataset rather than creating a new one, _if_ there is a column with the appropriate hashtag. Otherwise, it will always add new columns to the right side of the dataset.

**Overwrite existing values:** if checked, and _Use existing columns_ is also checked, the HXL Proxy will replace existing values in the original dataset; otherwise, it will add values only when the field is empty in the original dataset.

## Examples

TODO

## Use cases

TODO