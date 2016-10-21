<img src="http://www.clipular.com/c/5661975095017472.png?k=W-unmI-wacUFeBGDXV_9r1eszHE" alt="Clean Data filter form." width="300" align="right"/>
The **Clean data filter** in a [[Recipe]] automatically fixes small formatting inconsistencies with dates, numbers, character case, and whitespace.

## Options

Each of the options takes a list of [[tag patterns|Tag pattern]], separated by commas, like "sector-code,subsector". The hash sign "#" is optional.

**Normalise whitespace:** clean the whitespace in the matching columns. Removes any leading and trailing whitespace, and converts all internal whitespace (spaces, tabs, newlines, etc.) to a single space, so that (for example) " Food   Security " becomes "Food Security".

**Convert to uppercase:** convert the matching column(s) to uppercase, so that (for example) "WaSH" becomes "WASH".

**Convert to lowercase:** convert the matching column(s) to lowercase, so that (for example) "MarketPlace" becomes "marketplace".

**Standardise dates:** attempt to convert any dates found in the matching column(s) to standard ISO 8601 date format YYYY-MM-DD, so that (for example) "5/13/16" becomes "2016-05-13". If the HXL Proxy cannot convert the date, it leaves the original contents unchanged. **Note:** some dates, such as "5/6/2013", are ambiguous ("2013-05-06" or "2013-06-05"?). The HXL Proxy will take its best guess, but it is best to review the data afterwards.

**Standardise numbers:** attempt to convert any numbers found in the matching column(s) to machine-readable format, so that (for example) "2, 000" becomes "2000".  If the HXL Proxy cannot convert the number, it leaves the original contents unchanged.