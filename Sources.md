# Data sources

The HXL Proxy can read from any publicly-accessible online data source. It understands data in two formats:

1. Comma-separated values (expects "," as the separator, and UTF-8 as the character encoding).
2. Excel .xls or .xlsx format (allows specifying a tab by number).

## Special link handling

### Google Sheets

If you provide the top-level URL to a Google Sheet, the HXL Proxy will generate a CSV export of the sheet from Google Drive automatically. There is no need to share a link to the CSV export.

If you provide the link to a specific tab in a Google Sheet, the HXL Proxy will use that tab.

### Humanitarian Data Exchange (HDX)

If you provide a link to a _resource page_ on HDX, the HXL Proxy will download the latest version of that resource using the CKAN API. Whenever the data owner updates the resource, the HXL Proxy will see the newest version automatically.

If you provide a link to the downloadable data itself (e.g. a CSV or XLSX file), the HXL Proxy will always download that version of the data, even if the data owner updates the HDX resource.