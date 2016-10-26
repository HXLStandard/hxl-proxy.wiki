Computer programs can use the HXL Proxy as if it were a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) *[Application programming interface](https://en.wikipedia.org/wiki/Application_programming_interface)*.

There are two basic URL patterns available (substitute a different domain if you are using a local copy of the proxy):

    https://proxy.hxlstandard.org/data.<ext>
    https://proxy.hxlstandard.org/data/download/<basename>.<ext>

The _ext_ portion may be either "csv" for [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) data, or "json" for [JSON](https://en.wikipedia.org/wiki/JSON) data. In the second form, you can chose any custom download filename by setting the _basename_ appropriately, e.g. "2016-burundi-3w".

HTTP parameter | Required | Description | Example
--- | --- | --- | ---
url | yes | [[URL|Special URL handling]] of the original dataset. | http://example.org/data.csv
recipe | no | A [[JSON data recipe|JSON recipes]] for transforming the data. | [ {"filter":"count", "patterns":"org"} ]
force | no | If "on", skip input and output [[caching|Caching]]. | on
strip-headers | no | If "on", do not include text headers above the HXL hashtag row. This will ensure that there is only a single row of headers (the hashtags), for database import, etc. | on
max-rows | no | Maximum number of rows to display/download (0 or more). If not specified, HTML display will be limited to 5,000 rows, and CSV/JSON download will be unlimited. | 1000