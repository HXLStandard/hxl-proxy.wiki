<img src="http://www.clipular.com/c/5287845669634048.png?k=UwjYMXdADkv-Z0uqEfu81uwFwGE" alt="Map page form" width="300" align="right"/>

The **Map page** creates simple, choropleth (heat) maps based on a column containing p-codes and a column containing numeric values. You can pick both using a simple configuration form (along with the default country). This is not a full-featured mapping service, but rather, a simple way to preview datasets in map form, and to share those previews with others.

If you have individual records (e.g. a 3W activity report) rather than aggregated values, you can use the [[Count rows filter]] first to aggregate.

The filter takes advantage of a [P-code GitHub repository](https://github.com/HXLStandard/p-codes) that contains GeoJSON files under geographical p-codes, in country folders. You are welcome to use the data in the repository for your own mapping as well.

_[Live example](https://proxy.hxlstandard.org/data/map?default_country=GIN&pcode_tag=%23adm2%2Bcode&value_tag=%23meta%2Bcount&url=https%3A%2F%2Fdata.hdx.rwlabs.org%2Fdataset%2F417c7202-fe32-4f60-b54b-d06d4d6e18c1%2Fresource%2F3ee593d4-d7aa-4c7a-8c2c-5e5fd192bb45&filter01=count&count-tags01=adm2%2Bname%2Cadm2%2Bcode)_

## Options

When you first choose the _Map page,_ an alert will pop up asking you to choose the "Customise" button to set up the map. The following options are available:

**Default country:** specify the country, so that the HXL Proxy knows where to look for the P-codes. Only the countries listed are available, but the list of countries available is growing over time.

**Choose P-code column:** from the list of columns available, choose the one that contains the P-codes that you want to map (e.g. #adm2+code).

**Choose column containing a value:** from the list of columns available, choose the one that contains the numeric value you want to map (e.g. #affected).