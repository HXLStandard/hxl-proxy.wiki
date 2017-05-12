<img src="http://www.clipular.com/c/5395984993746944.png?k=SLmK49iuUGVa5vsiv-fzLzUbQ_g" alt="Chart page" width="300" align="right"/>

The **Chart page** allows to you make simple diagrams from the data you generated on the [[Recipe page]]. The goal of this feature isn't to provide full-fledged visualisation and analysis support, but to allow you to generate and share quick-and-dirty visualisations, and to run some sanity checks on your data. The page supports generating a bar graph, column graph, or pie chart from _one_ numeric column in your data, or alternatively, to count rows and chart the number of matches.

You can switch among chart types using the tabs.

_[Live demo](https://dev.proxy.hxlstandard.org/data/chart?label_tag=%23date%2Byear&value_tag=%23affected%2Bdeaths%2Btotal&url=https%3A%2F%2Fdata.hdx.rwlabs.org%2Fdataset%2Fd186cb1c-817c-4e0a-bcb9-e5d96179a3a6%2Fresource%2Fa7357b01-094c-4d89-ae4d-58819199f8ba&tagger-02-header=country+name&tagger-01-header=country+code&tagger-default-tag=date%2Blabel&tagger-02-tag=country%2Bname&header-row=1&tagger-01-tag=country%2Bcode&explode-header-att02=header&rename-newtag03=date%2Byear&rename-oldtag03=date%2Bheader&filter02=explode&sort-tags06=date%2Byear&select-query01-01=country%2Bcode%3Dafg&rename-oldtag04=date%2Bvalue&filter04=rename&filter03=rename&header-row=1&rename-header03=Year&filter01=select&select-query05-01=affected%2Bdeaths%21~%5E%24&rename-header04=Cholera+deaths&rename-newtag04=affected%2Bdeaths%2Btotal&filter05=select&explode-value-att02=value&filter06=sort)_

## Options

When the chart first appears, it probably will not display the data you want. To change the display, choose the _Customise_ button near the top right of your screen.

**Choose filter column:** if you select a column here, the HXL Proxy will make it available as an interactive filter. For example, if you choose #org, the user will be able to choose a specific organisation to chart, using a drop-down menu.

**Choose a tag:** if you select a column here, the HXL Proxy will count the number of times each unique value appears in the column (as with the [[Count rows filter]]) and chart that. Specify this option or _Choose column already containing a count,_ but not both.

**Choose column as label:** by default, the HXL Proxy will use the first tagged column as a label for the charts. To choose a different column (e.g. #date), use this field.

**Choose column already containing a count:** if your dataset already contains a numeric column, you can choose it here. Specify this option or __Choose a tag,_ but not both.

## Use cases

<img src="http://www.clipular.com/c/6001051060928512.png?k=P8Yz3nL8kyJIpP2Wt1s-lYwsT-E" alt="Chart example" width="300" align="right"/>

Use this page to generate quick overviews of your data, and to share those visualisations with others: just copy the link from the browser address bar, or create a bookmark, and the chart will update whenever your source data does.

Use a **pie chart** to show the relative sizes of a small number things, such as the number of people in need in each sector.

Use a **bar graph** or **column graph** to display sequential/series data, such as values for different dates.

Use a **bar graph** (stacked vertically) when you have a lot of different values to display. You may also consider using the _filter_ field, above.