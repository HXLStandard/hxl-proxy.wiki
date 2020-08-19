**Kobo** is an open-source survey system that runs on Android devices and over the web, and has built-in support for associating HXL hashtags with survey questions. OCHA provides a hosted instance of Kobo free of charge for use by the humanitarian community at https://kobo.humanitarianresponse.info

The HXL Proxy can extract in-progress survey results from OCHA's Kobo instance and make them available on the web for use in dashboards and other visualisations.

> **Caution:** It is essential that you remove any _personally-identifiable information_ (PII) from the survey results before sharing them publicly on the web, using a HXL Proxy [[recipe|Recipe page]]. The [[Privacy and protection use cases|Use-cases#user-content-privacy-and-protection]] contain examples of recipes for removing or aggregating private data.

## 1. Get your Kobo API token

Every Kobo account has a special token that you can use to allow third-party applications to access your data without the need for you to share your password. Go to https://kobo.humanitarianresponse.info/#/account-settings (logging in if necessary) and scroll down until you see the section _API token:_

<img src="https://raw.githubusercontent.com/wiki/HXLStandard/hxl-proxy/screenshots/kobo-api-token.png" alt="Kobo API token field (screenshot)" width="400" />

When you select the "eye" icon on the right, the token will become visible. Copy this and save it in a secure place: you will need it every time you want to set up access to Kobo from any third-party application. The token should consist of 40 letters and digits, like this:

    f402c62f611a95a40b4f6c47ab17f8e2e374ed

## 2. Find the URL of your Kobo survey

When you're logged into Kobo, you will find a list of your surveys at https://kobo.humanitarianresponse.info/#/forms Select the one that you'd like to open with the HXL Proxy.

<img src="https://raw.githubusercontent.com/wiki/HXLStandard/hxl-proxy/screenshots/kobo-survey-list.png" alt="Kobo survey list (screenshot)" width="600" />

When you have opened the survey, it will look like this:

<img src="https://raw.githubusercontent.com/wiki/HXLStandard/hxl-proxy/screenshots/kobo-survey-page.png" alt="Kobo survey page (screenshot)" width="600" />

Copy and save the URL of this web page, which will be in the format ``https://kobo.humanitarianresponse.info/#/forms/445e3cd1032b85fa7ad15d/summary`` (where "``445e3cd1032b85fa7ad15d``" is the unique identifier for your survey).

## 3. Open the survey in the HXL Proxy

Now you have the two critical pieces of information that you need for the HXL Proxy to read your survey data:

1. Your personal API access token (example: ``f402c62f611a95a40b4f6c47ab17f8e2e374ed``)
2. The URL of your Kobo survey page (example: ``https://kobo.humanitarianresponse.info/#/forms/445e3cd1032b85fa7ad15d/summary``)

Visit https://proxy.hxlstandard.org/data/source and enter the survey URL into the field and select "Next":

<img src="https://raw.githubusercontent.com/wiki/HXLStandard/hxl-proxy/screenshots/proxy-kobo-source.png" alt="Source page (screenshot)" width="600" />

## 4. Create your saved recipe

Because the Kobo form requires authentication, the HXL Proxy will take you directly to the [[Save recipe page]]. At a minimum, you will need to enter a title for your recipe, and a password for modifying it. You also need to enter your Kobo API token with the word "TOKEN" before it (e.g. ``TOKEN f402c62f611a95a40b4f6c47ab17f8e2e374ed``) into the "Authorisation token" field. Then select "Save".

<img src="https://raw.githubusercontent.com/wiki/HXLStandard/hxl-proxy/screenshots/proxy-kobo-save.png" alt="Save page (screenshot)" width="600" />

## 5. Save your short link

After you save your recipe, you will see a display of your data, with a short link like https://proxy.hxlstandard.org/data/ea84e3

<img src="https://raw.githubusercontent.com/wiki/HXLStandard/hxl-proxy/screenshots/proxy-kobo-view.png" alt="View page (screenshot)" width="600" />

Bookmark this URL, so that you can retrieve it later. This is a link you can share publicly, and it includes direct download links for CSV and JSON versions of you data. Before you share the link, however, you will likely need to add some recipe filters to make the data suitable for public use. See [[Recipe page]] and [[Privacy and protection use cases|Use-cases#user-content-privacy-and-protection]] for details.

> **Note:** If you have not defined HXL hashtags in your Kobo survey schema, the HXL Proxy will take you to the [[Tagger page]] first.

## 6. Share

After you have applied suitable filters, you may share the links, use them to drive visualisations or dashboards, etc. Users will not be able to see your private Kobo API token or the link to the original survey data

To reduce the load on the Kobo server, the HXL Proxy will not create exports closer than four hours apart, so it can take up to four hours for new survey results to appear in the data from the HXL Proxy.


