<img src="http://www.clipular.com/c/5652087449059328.png?k=Igl09xv5F9t7eipsugSxHKfiIFw" alt="HXL Proxy Recipe page" width="300" align="right"/>

The **Recipe page** is the heart of the HXL Proxy. Here, you define a series of steps ([[Filters]]) to transform the data into a different state: for example, you might add or remove columns, change the general shape of the data, produce a report (similar to a pivot table), automatically clean dates and numbers, replace text, and many other steps.

In the typical workflow, you arrive here from the [[Source page]] or [[Tagger page]].

When you are finished editing the recipe, the _Done filters_ button will take you to the [[View page]], where you can browse or download the result of your recipe.

_[Live demo](https://proxy.hxlstandard.org/data/edit?filter01=explode&explode-header-att01=header&explode-value-att01=value&filter02=rename&rename-oldtag02=affected%2Bheader&rename-newtag02=date%2Byear&rename-header02=Year&filter03=rename&rename-oldtag03=affected%2Bvalue&rename-newtag03=affected&rename-header03=Number+of+people+affected&filter04=select&select-query04-01=affected%3E100&tagger-match-all=on&tagger-02-header=country+name&header-row=1&tagger-01-header=country+code&tagger-02-tag=%23country%2Bname&tagger-01-tag=%23country%2Bcode&tagger-default-tag=%23affected%2Blabel&url=https%3A%2F%2Fdata.hdx.rwlabs.org%2Fdataset%2Fd1154122-e7c1-4623-9313-bdf358ebb32b%2Fresource%2Fa7268861-3c49-43d5-8e5e-dd07112e3f4a)_

## Options

**Strip text headers:** remove the text headers and leaves only the HXL hashtags. This is useful when you need to use HXL data with tools that allow only one header row. 

**Never cache:** show changes in the source data instantly. See the [[Caching]] article for details.

**Download filename:** specify a basename for downloadable data. For example, if you enter "survey-data" as the value, the download filename for CSV data will be "survey-data.csv" and the download filename for JSON data will be "survey-data.json". 

**Max rows:** limit the number of rows that the HXL Proxy will return for a dataset (useful for previews, avoiding DoS attacks, etc.).

## Filters

For the recipe, you define a series of [[Filters]]. Each filter reads the data from the previous filter (or original source), changes it in some way, then passes it on to the next filter (or final output). You can rearrange the filters using the drag handles to the left of each one, or delete them using the [x] box to the right. 

See the [[Filters]] page for a list of the filter forms available.

## For coders

As an alternative to defining filters via forms, advanced software developers may choose to use [[JSON recipes]].