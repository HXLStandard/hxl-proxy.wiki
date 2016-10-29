<img src="http://www.clipular.com/c/5943850057334784.png?k=CyBxRnBXlTKix06xoLWBhRWzFeg" alt="Deduplicate rows filter form" width="300" align="right"/>
The **Deduplicate rows filter** removes duplicated rows from a HXL dataset. By default, the filter looks for rows where _all_ tagged columns have identical values, but you can specify a specific set of columns to look at instead (ignoring the rest). The filter will keep the _first_ instance of each duplicated column (use a [[Sort filter]] first to change the order of the rows if necessary, e.g. sorting by date).

## Options

**Tags to look at for deduplication:** a list of [[tag patterns|Tag patterns]] for the columns that make a row unique (e.g. "activity+code,date"). If omitted, then all tagged columns must match.

**Deduplicate only rows matching this query:** a [[row query|Row query]] matching the rows that should be considered. The HXL Proxy will ignore any row not matching the query during the deduplication process.

## Example

### Before

#org | #sector | #adm1 | #date
--- | --- | --- | ---
