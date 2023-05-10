<img src="http://www.clipular.com/c/6296126160633856.png?k=8XxU2bKFK7yZhHSJXhaP4KcopgQ" alt="Caching checkbox" style="border:1px solid" width="300" align="right"/>

For better performance (and to reduce load on data sources), the HXL Proxy caches all of its input and output files for **one hour.** That means that, in the most extreme case it could nearly 2 hours for a change in your source data to appear in the HXL Proxy output.

If it is important to see changes right away, you can bypass caching by checking the _Never cache_ box on the [[Recipe page]]. Note that your recipes may run more slowly, and you may place a heavy load on your [[data source|Source page]] if a visualisation or similar tool makes frequent requests.

Note that you will _always_ see the latest output version when you're working on the _Data recipe_ page (the HXL Proxy caches only input in that case).

## URL parameter

The associated URL parameter is _force,_ so adding "&force=on" to a HXL Proxy link will also turn off caching.

## P-codes

The [[P-code service]] caches for 7 days, to reduce the load on the upstream API.
