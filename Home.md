<img src="http://www.clipular.com/c/6473600098107392.png?k=IyUO4urbBhPKQ7aI5MB3oDvEIHE" alt="HXL Proxy screenshot." width="300" align="right"/>
Welcome to the **[HXL Proxy](https://proxy.hxlstandard.org)**, a tool for cleaning, transforming, merging, and validating data tagged using the [Humanitarian Exchange Language](http://hxlstandard.org) (HXL) standard. 

The HXL Proxy lets you perform many operations that would normally require a database, even when the datasets are distributed across the Web and cloud services. 

You create a recipe that contains a series of steps for transforming the data. The result is a download link that you can share with people or post to services like the [Humanitarian Data Exchange](https://data.humdata.org) (HDX), and the output will update automatically whenever the source dataset changes.

The HXL Proxy is designed for high performance, works anonymously, and has been tested with source datasets up to 500,000 rows.

More details are available in the [[Use cases]].

## Core workflow

When you're using the HXL Proxy, you'll generally start at https://proxy.hxlstandard.org and then follow these steps:

1. **[[Source page]]:** select the online data source by entering a URL directly, or choosing from HDX, Google Drive, or Dropbox.
2. **[[Tagger page]]:** (optional) if the source is not HXL-tagged, define the tags to add automatically.
3. **[[Recipe page]]:** define a series of steps to transform the data dynamically.
4. **[[View page]]:** browse the transformed data, and get a link to download it in CSV or JSON format.

## Other pages

* [[Save page]]
* [[Chart page]]
* [[Map page]]
* [[Validation page]]

## General topics

* [[Caching]]
* [[Downloading]]
* [[HXL schemas]]
* [[Tag patterns]]
* [[Row queries]]
* [[Replacement maps]]
* [[Special URL handling]]

## For developers

* [[Using the HXL Proxy as an API|API]]
* [[JSON recipes]]
* [[JSON data sources]]
* [[JSON taggers]]