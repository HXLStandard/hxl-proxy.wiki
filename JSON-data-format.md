In addition to reading [CSV](https://en.wikipedia.org/wiki/Comma-separated_values), [Google Sheets](https://sheets.google.com) and [Microsoft Excel](https://en.wikipedia.org/wiki/Microsoft_Excel) formats, the HXL Proxy can read and write data in a simple, row-oriented [JSON](https://en.wikipedia.org/wiki/JSON) format. The format mimics a spreadsheet by providing a list of rows, each of which is a list of values. One of the rows should contain HXL hashtags, as in a spreadsheet:

```
[
  ["Province", "District", "Number of people affected"],
  ["#adm1 +name", "#adm2 +name", "#affected"],
  ["Capital", "Cornice Ward", 200],
  ["Capital", "Business Ward", 150],
  ["Plains", "Forest Distict", 800]
]
```

To export any HXL dataset in this format (regardless of its original format), see the [[View page]].