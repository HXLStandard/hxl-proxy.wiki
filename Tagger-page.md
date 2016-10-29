<img src="http://www.clipular.com/c/5930484773421056.png?k=iRkRjFA57ZZnwRbz6dv8rHfcyws" alt="HXL Proxy tagger" width="300" align="right"/>
The HXL Proxy's **Tagger page** opens automatically when you choose a data source without HXL tags on the initial [[Source page]]. There are two steps:

1. Select the last header row.
2. Define hashtags (and optionally, attributes) for some or all of the columns, based on the header text.

When you are done tagging, the HXL Proxy will take you to the [[Recipe page]].

For coders, there is also a [[JSON taggers]] specification.

_[Live demo](https://proxy.hxlstandard.org/data/tagger?url=https%3A//data.hdx.rwlabs.org/dataset/d1154122-e7c1-4623-9313-bdf358ebb32b/resource/a7268861-3c49-43d5-8e5e-dd07112e3f4a)_

## Selecting the last header row

You need to let the tagger know which is the last row of headers in the data, by selecting the button beside that row in the preview. The Tagger will use that row as the template for tagging the dataset, and will redirect you to the main Tagger form.

## Defining the hashtags

The Tagger presents a form listing the header text and letting you enter a hashtag for matching each text pattern. Note that the the Tagger matches based on text, _not_ on the column number: that means that if there are two columns with exactly the same header text, the first match will apply to both of them.

You must enter at least one hashtag, but may leave any number of other columns blank. See _Default HXL hashtag_ below for more information.

### Match full header text

If the "Match full header text?" box is checked (as it is by default), then the Tagger will match all of the header text (case-insensitive, and ignoring differences in whitespace and punctuation).  If the box is unchecked, then the Tagger will match substrings of the header text, so that "country" will match both "Country" and "Country code". Use this feature with care.

### Default HXL hashtag

If you enter a hashtag in this box, the Tagger will use it for any header that doesn't have a hashtag defined. This can be especially useful with the HXL _+label_ attribute, as in the following example:

<table>
<thead>
<tr>
<th>Country</th>
<th>Country code</th>
<th>2013</th>
<th>2014</th>
<th>2015</th>
</tr>
<tr>
<th>#country+name</th>
<th>#country+code</th>
<th>#affected+label</th>
<th>#affected+label</th>
<th>#affected+label</th>
</tr>
</thead>
<tbody>
<tr>
<td>AFG</td>
<td>Afghanistan</td>
<td>460</td>
<td>510</td>
<td>320</td>
</tr>
<tr>
<td>AGO</td>
<td>Angola</td>
<td>450</td>
<td>200</td>
<td>115</td>
</tr>
<tr>
<td>ALB</td>
<td>Albania</td>
<td>27</td>
<td>130</td>
<td>83</td>
</tr>
</tbody>
</table>

Instead of defining separate mappings for the "2013", "2014", and "2015" headers, you can simply assign _#affected+label_ as the default HXL hashtag. 

## For coders

As an alternative to defining the tagger via forms, advanced software developers may choose to use [[JSON taggers]] specification.

