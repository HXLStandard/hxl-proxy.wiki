_(For coders)_

A **JSON tagger** is a [JSON](https://en.wikipedia.org/wiki/JSON) specification for adding [HXL hashtags](http://hxlstandard.org) to an untagged dataset, an optional part of a [[JSON processing spec|JSON processing specs]] (the value of the top-level _tagger_ property).

## Properties

The JSON tagger is an object (dictionary) with the following properties:

Property | Required | Description | Example
--- | --- | --- | ---
specs | yes | A JSON object (dictionary) with header text as keys and HXL tagspecs as values ("#" is optional in the tagspecs). The keys match substrings unless the _match_all_ property is specified, and always ignore character case, whitespace, and punctuation. | ``{"Cluster": "#sector", "Province", "#adm1+name"}``
default_tag | no | A HXL tagspec to apply to any columns that don't match one of the _specs._ | affected+label
match_all | no | If the value is truthy, the keys in the _specs_ property must match the entire header text rather than just a substring. | 1

## Example

The value of the _tagger_ property in the [[processing spec|JSON processing specs]] is the tagging info:

```
{
    "input": "http://example.org/untagged-dataset.csv",
    "tagger": {
        "default_tag": "affected+label",
        "match_all": 1,
        "specs": {
            "country": "#country+name",
            "country code": "#country+code"
        }
    },
    "recipe": [
        {
            "filter": "count",
            "patterns": "sector"
        }
    ]
}
````