The HXL Proxy supports a simple transactional API for validation at the endpoint ``/actions/validate``

Supported method: POST

## Parameters
One of these two is required, and they are mutually-exclusive:
* *content* - the HXL dataset as a file upload
* *url* - a URL pointing to the HXL dataset

One of these two is optional, and they are mutually-exclusive (if omitted, the HXL Proxy will use a built-in default schema):
* *schema\_content* - the [[HXL schema|HXL schemas]] as a file upload
* *schema\_url* - a URL pointing to the HXL schema

## Result
The service will return an HTTP status code of 200 with a JSON [[Validation report|Validation reports]] as content unless there was an low-level error (e.g. the data wasn't accessible), in which case there will be an appropriate HTTP error status code and a JSON description of the error as content.