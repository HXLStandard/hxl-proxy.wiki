The HXL Proxy's **Data-preview-sheets service** returns a preview of the sheets names for any tabular data source that the HXL Proxy can read. If the data source is a csv or Google Sheets it will output a "Default" name. For a data source with multiple sheets the HXL Proxy will generate a list with sheets names. Note there is no data preview in the output, only the sheets names. The service is located at https://proxy.hxlstandard.org/api/data-preview-sheets.json (for JSON output) and https://proxy.hxlstandard.org/api/data-preview-sheets.csv (for CSV output), and accepts the following GET parameters:

| Parameter | Is required? | Description |
| -- | -- | -- |
| **url** | yes | URL of the dataset to preview (must be publicly readable) |
| _force_ | no | If the value is "on", skip caching (defaults to a one-hour cache for both input and output) |

The results include a CORS header to allow in-browser Javascript use.

## Examples

Preview a Google Sheet, all rows, and return the results as JSON:

https://proxy.hxlstandard.org/api/data-preview-sheets.json?url=https%3A%2F%2Fdocs.google.com%2Fspreadsheets%2Fd%2F1ytPD-f4a8CbNKTfMS3EqZOpBo9LWCk_NDKxJCgmpXA8%2Fedit%23gid%3D1101521524

Same as the above, but with CSV output (UTF-8 character encoding):

https://proxy.hxlstandard.org/api/data-preview-sheets.csv?url=https%3A%2F%2Fdocs.google.com%2Fspreadsheets%2Fd%2F1ytPD-f4a8CbNKTfMS3EqZOpBo9LWCk_NDKxJCgmpXA8%2Fedit%23gid%3D1101521524

