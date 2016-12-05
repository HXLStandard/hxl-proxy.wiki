_Note: you can preview newer features before release at the [Beta site](https://beta.proxy.hxlstandard.org)._

## Version 1.0 (deployed 2016-12-05)

https://proxy.hxlstandard.org

### New features

* Added the ability to rearrange and delete filters on the [[Recipe page]].
* Substantial changes to the [[Count rows filter]], to allow multiple aggregations at once, and allow the user to specify headers and hashtags without needing extra [[Rename column filters|Rename column filter]].
* Added support for [[JSON recipes]], so that developers can specify sophisticated transformations without going through the forms interface.
* Added [[row queries]] to the [[Clean data filter]], [[Count rows filter]], [[Deduplicate rows filter]], [[Replace data filter]], and [[Replace data (mapping table) filter]], so that you can apply them selectively to just _part_ of a dataset.
* The [[Append datasets filter]] now supports multiple datasets in a single step.
* A new (hidden) page https://proxy.hxlstandard.org/hxl-test allows you quickly to test whether a URL points to a HXL-tagged dataset.
* There is a "Max rows" field on the [[Recipe page]] that allows you to limit the size of dataset returned.

### Other changes

* Choosing "Never cache" on the [[Recipe page]] now works for input as well as output.
* The [[View page]] never shows more than 5,000 rows of data in the browser, to avoid timeouts (but you can still download the full output as CSV or JSON, currently tested up to 500,000 rows). 

## Version 0.6 (deployed 2016-09-16)

* The Proxy now caches input for up to an hour, so that multiple requests for applying different recipes to the same [[source|Source page]] would put a heavy load on the original server.
* Better error reporting for an untagged or unavailable Google Sheet.
* Removed the sidebar with images of the [HXL postcard](http://hxlstandard.org/postcards/), since it was slowing page loads in lower-bandwidth environments.
* Started adding support to make filters on the [[Recipe page]] sortable (not fully functional yet).
