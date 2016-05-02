The [[count filter]] performs the same function as a [_pivot table_](https://en.wikipedia.org/wiki/Pivot_table) in a spreadsheet like Excel: it allows you to aggregate your data to a higher-level, combining (and counting/summing/etc.) rows with similar values.

**Simple examples**

Consider the following activity data:

|#org             |#sector   |#adm1    |#targeted|
|-----------------|----------|---------|---------|
|UNICEF           |Education |Coast    |5000     |
|IOM              |CCCM      |Plains   |2500     |
|Save the Children|Education |Plains   |3000     |
|IOM              |CCCM      |Mountains|1100     |
|UNICEF           |WASH      |Coast    |10000    |

Running a simple _count_ filter on #adm1 will provide the report number of activities for each province:

|#adm1    |#meta +count|
|---------|------------|
|Coast    |2           |
|Mountains|1           |
|Plains   |2           |

You could do the same for organisations:

|#org             |#meta +count|
|-----------------|------------|
|IOM              |2           |
|Save the Children|1           |
|UNICEF           |2           |

It's also possible to count combinations:

|#org             |#sector  |#meta +count|
|-----------------|---------|------------|
|IOM              |CCCM     |2           |
|Save the Children|Education|1           |
|UNICEF           |Education|1           |
|UNICEF           |WASH     |1           |

Finally, as with a spreadsheet pivot table, it is possible to calculate sums, averages, and minimum and maximum values:

|#sector  |#meta +sum|
|---------|----------|
|CCCM     |10000     |
|Education|8000      |
|WASH     |3600      |

**Advantages and disadvantages**

***Advantages compared to spreadsheet pivot tables***

* Works uniformly with data from APIs, etc.
* Viewable in a web browser.
* Can prepare JSON data for use in web visualisations.
* Can be combined with other filters for complex transformations.

***Disadvantages compared to spreadsheet pivot tables***

* Doesn't work offline.

