A **Tag pattern** matches HXL hashtags in queries and other HXL Proxy functionality. The tag pattern looks a lot like a hashtag, except that it can include attributes beginning with "-" as well as "+":

    #country +code -dest  

As with regular attributes, internal whitespace is optional, so "#country+code-dest" and "#country +code -dest" have the same meaning. Order of attributes is not significant.

## Matching rules

1. The hashtag portion of the pattern must always match the hashtag specification.
2. Any attribute beginning with "+" in the pattern must be present in the target hashtag specification.
3. Any attribute beginning with "-" in the pattern must _not_ be present in the target hashtag specification.
4. Any attribute not included in the pattern may optionally be present in target hashtag specification.

## Examples

Pattern  | Description | Matching hashtags | Non-matching hashtags
-------- | ----------- | ----------------- | ---------------------
#country | The core hashtag must be #country, with any or no attributes | #country, #country +code | #adm1
#country +code | The core hashtag must be #country, and at least the +code attribute must be present | #country  +code, #country +iso3 +code | #country, #country +iso3
#country -code | The core hashtag must be #country, and the +code attribute must _not_ be present | #country, #country +name | #country +code, #country +iso3 +code
#country -dest +code | The core hashtag must be #country, the +dest attribute must _not_ be present, and the +code attribute must be present | #country +code, #country +source +code | #country +dest +name, #country +dest +code