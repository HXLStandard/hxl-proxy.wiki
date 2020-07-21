The HXL Proxy is able to read HXL-hashtagged survey results directly from https://kobo.humanitarianresponse.info with a few extra steps:

1. Log into https://kobo.humanitarianresponse.info

2. Navigate to https://kobo.humanitarianresponse.info/#/account-settings then scroll down to "API token", click the eye-shaped icon to make the token visible, and copy it. The token will be a 40-character sequence of apparently-random letters and digits like this: ``098f6bcd4621d373cade4e832627b4f62145971c`` (save for future use; it will be the same for all your Kobo surveys).

3. Still in Kobo, navigate to your survey's landing page. It should look like this: ``https://kobo.humanitarianresponse.info/#/forms/<asset_id>/summary`` (where <asset_id> is a different sequence of apparently-random characters).

4. Paste the survey URL (from the browser address bar) into the [[Source page]] of the HXL Proxy in a different tab.

5. The Proxy will immediately redirect you to the [[Save page]] and prompt you to create a new saved recipe. In addition to the usual form fields, you will see a new one _Authorisation token (for Kobo or HDX)_ — in this field, enter "Token" followed by your API token from step 2 (e.g. "Token 098f6bcd4621d373cade4e832627b4f62145971c").

6. When you save, you will have a regular HXL Proxy saved recipe with a public read-only link. You can use the [[Recipe page]] to aggregate or remove sensitive data before sharing the link. The original survey data and the link to it will be hidden.

**Note:** The HXL Proxy will create a maximum of one new export for every 4 hours for a survey, to avoid overwhelming the server with repeated requests. The HXL Proxy also has a one-hour cache by default (though you can disable it), so it can take up to five hours for new survey results to appear in the Proxy.

Here is an example of a saved dataset with raw data from a simple test survey on Kobo: https://beta.proxy.hxlstandard.org/data/922538 (normally, you would remove most of the untagged, Kobo-specific columns using the [[Cut columns filter]], and aggregate using the [[Count rows filter]] and/or remove sensitive data using the [[Select rows filter]]).