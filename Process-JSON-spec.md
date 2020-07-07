The **Process JSON spec** API endpoint at ``/api/from-json.<EXT>`` accepts a [[JSON processing spec|JSON processing specs]]—either directly, or via URL reference—and runs the processing chain defined in it, returning the output data. The allowed values for <EXT> are ".csv", ".json", or ".objects.json". The endpoint supports only GET requests.

## Parameters

Either _spec-url_ or _spec-json_ is required (but not both).

Property | Type | Description
-- | -- | --
**spec-url** | URL | The URL of an external [[processing spec|JSON processing specs]] to apply.
**spec-json** | JSON | The actual content of a processing spec to apply.
format | "csv"\|"json"\|"objects.json\" | The output format (overriding the extension in the API call).
verify_ssl | boolean | If _false,_ do not verify the SSL certificate if downloading the processing spec from a URL (useful for self-signed certs).
filename | string | If specified, use this for the output filename with the HTTP _Content-Disposition_ header.
force | "on" | If specified, do not cache the input processing spec.

## Example

```
https://proxy.hxlstandard.org/api/from-spec.json?spec-url=http%3A%2F%2Fexample.org%2Fhxl-spec.json
```
