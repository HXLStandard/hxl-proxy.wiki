<img src="http://www.clipular.com/c/4762421085077504.png?k=PHjFc96l6h0fxvTsFefkN2NlJjQ" alt="Append datasets filter form." width="300" align="right"/>

The **Append datasets filter** on the [[Recipe page]] lets you combine multiple datasets of the (roughly) same type to make a longer dataset. This filter is especially useful when several different organisations are collecting data (e.g. for a 3W or assessment), and you need to combine their separate datasets into a single master dataset.

The current dataset (the one you chose on the [[Source page]], with any transformations from previous recipe steps) is the master template. The datasets you choose here will be appended, with columns rearranged to the same order as in the master. If any columns from the master are missing in the appended datasets, they'll simply be left blank.

The best practice is to make the master an empty template, arranging the columns in the correct order, and then to append all of the other datasets.

See also [[Append datasets (external list) filter]] if you want to maintain a list of the datasets outside of the HXL Proxy.

## Options

**Exclude columns not in the current dataset:** if checked, any columns in the appended datasets that are not in the master will be ignored. If not checked, the columns will be added to the right side of the dataset (and left blank for datasets without them).

**URL of additional dataset:** enter the URL of one dataset to append. There are choosers here for HDX, Google Drive, and Dropbox, just as there are on the [[Source page]].

**Add another URL:** add a form field for an additional dataset to append.

**Append only rows matching this query:** a [[row query|Row queries]] to filter the rows that will be appended from the other datasets (e.g. "#sector=WASH").

## Typical use case

Five organisations are collaborating on an assessment using similar templates (with compatible HXL tags). The assessments don't all have exactly the same columns or column order. Each organisation saves its own results to a common Dropbox folder. The information lead sets up an _Append datasets filter_ in the HXL Proxy, which always has an up-to-date copy of the merged datasets: whenever any of the organisations adds rows and saves, the changes are reflected in the combined data more-or-less immediately (see [[Caching]] for details).

## Example

### Before

Base dataset:

| #org         | #sector   | #output+activities |
| ------------ | --------- | ------------------ |
| Red Cross    | Shelter   | 15                 |
| UNICEF       | Education | 23                 |
| MSF          | Health    | 12                 |

Dataset to append:

| #sector       | #output+activities | #org              |          
| ------------- | ------------------ | ------------------|
| Food Security | 3                  | Oxfam             |
| Food Security | 1                  | ACF               |
| Education     | 8                  | Save the Children |

### After

| #org              | #sector       | #output+activities |
| ----------------- | ------------- | ------------------ |
| Red Cross         | Shelter       | 15                 |
| UNICEF            | Education     | 23                 |
| MSF               | Health        | 12                 |
| Oxfam             | Food Security | 3                  |
| ACF               | Food Security | 1                  |
| Save the Children | Education     | 8                  |

