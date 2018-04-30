<img src="http://www.clipular.com/c/6695220553187328.png?k=KtMFrehVGnpoTP6ZVn0yQQny3Ek" alt="Validation page form" width="300" align="right"/>

The **Validation page** allows you to use a [[HXL schema|HXL schemas]] to check a HXL-tagged dataset automatically and provide interactive feedback.  The default schema is very permissive, but you can create domain-specific schemas that report errors where certain columns (e.g. #activity) are missing, blank, or out of range.

The link "Download as JSON" at the top of the page allows you to download the report as a machine-readable JSON [[Validation report|Validation reports]].

The HXL Proxy also recognises a GET or POST parameter _schema\_content_ containing extra inline schema content, though there is currently no UI support for that.

## Options

**Change schema:** you can provide the URL of a custom schema that providers stricter checking and more-targetted feedback, and can use the choosers for HDX, Google Sheets, or Dropbox to locate it.

**Minimum error level:** by default, the validation page shows information and warning messages as well as errors. To unclutter the display and focus only on high-priority issues, you can set the minimum error level to "Warnings" or "Errors" instead.

## Screens

### Main screen

The **main screen** (pictured above) gives an overview of the different _categories_ of errors, warnings, and information messages found. The Proxy provides the explanation given in the [[HXL schema|HXL schemas]] for each one, so you can customise them as desired. For each category, you can see the number of instances, and open the _drill-down screen_ to see a full listing. 

### Drill-down screen

<img src="http://www.clipular.com/c/6355718320160768.png?k=JyowUT5gv9cvNOIKA_CRXHChbp0" alt="Error drill-down screen" width="150" align="right"/>

The **drill-down** screen lists all instances of a category of error, warning, or information message. For each one, you can see the row number, the column's hashtag, and the value that appeared in the dataset. You can select the row number to see the error in context on the [[View page]].


## Use cases

If a dataset is stored somewhere that it's continuously online, such as a Google Sheet or Dropbox folder, data providers can get instant feedback on any changes by bookmarking their validation page and then refreshing it.

A customised [[HXL schema|HXL schemas]] allows you to give very specific feedback to data providers, including recommendations on how to improve their data.