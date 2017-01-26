<img src="http://www.clipular.com/c/5838143129649152.png?k=BsMV8FE0U0rMWshgBIFf-CMUGos" alt="HXL Proxy data source page" width="300" align="right"/>
The **Source page** is the normal starting page when working with the HXL Proxy's interactive interface. The HXL Proxy can read from any publicly-accessible online data source. It understands data in two formats:

1. Comma-separated values (expects "," as the separator, and UTF-8 as the character encoding).
2. Excel .xls or .xlsx format (allows specifying a tab by number).

The [HXL Proxy home page](https://proxy.hxlstandard.org) allows you to enter a URL directly (e.g. for CSV data from an API), or to choose from HDX, Google Drive, or Dropbox using an interactive browser.

If you select a dataset that does not yet contain HXL hashtags, the HXL Proxy will redirect you to the [[Tagger page]]; otherwise, it will take you directly to the [[Recipe page]].

See [[Special URL handling]] for information about special support for URLs from HDX, Google Drive, and Dropbox.

_[Live demo](https://proxy.hxlstandard.org/data/source)_

## Options

* **Tab #** — the tab number (1 or higher). Applies only if the source is an Excel workbook.
* **Verify SSL certs** — if unchecked, skip verification of SSL certificates. This is useful for working with data on servers with self-signed certificates. Checked by default.

## For coders

Advanced software developers may choose to use the [[API]] instead of defining transformations via forms.

