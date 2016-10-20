<img src="http://www.clipular.com/c/4761936025878528.png?k=Ki7xmtbtxMoagt1CitKbOV4KiVc" alt="HXL Proxy data source page" width="300" align="right"/>
The HXL Proxy can read from any publicly-accessible online data source. It understands data in two formats:

1. Comma-separated values (expects "," as the separator, and UTF-8 as the character encoding).
2. Excel .xls or .xlsx format (allows specifying a tab by number).

The [HXL Proxy home page](https://proxy.hxlstandard.org) allows you to enter a URL directly (e.g. for CSV data from an API), or to choose from HDX, Google Drive, or Dropbox using an interactive browser.

If you select a dataset that does not yet contain HXL hashtags, the HXL Proxy will redirect you to the [[Tagger]]; otherwise, it will take you directly to the [[Recipe]] page.

**Demo link:** https://proxy.hxlstandard.org/data/source

## Special link handling

### Humanitarian Data Exchange (HDX) links

If you provide a link to a _resource page_ on HDX, the HXL Proxy will download the latest version of that resource using the CKAN API. Whenever the data owner updates the resource, the HXL Proxy will see the newest version automatically.

If you provide a link to the downloadable data itself (e.g. a CSV or XLSX file), the HXL Proxy will always download that version of the data, even if the data owner updates the HDX resource.

### Google Sheets links

If you provide the top-level URL to a Google Sheet, the HXL Proxy will generate a CSV export of the sheet from Google Drive automatically. There is no need to share a link to the CSV export.

If you provide the link to a specific tab in a Google Sheet, the HXL Proxy will use that tab.

### Dropbox links

If you select a file on Dropbox, the HXL Proxy will always use the latest version of that file (e.g. an Excel spreadsheet). If you save the file on your computer, and the computer syncs to Dropbox, then the HXL Proxy will also have access to the latest version (though there may be a short delay due to [[Caching]]).