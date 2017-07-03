  
Various visualizations are available to display the data. If no visualization is specified the module will try to select an appropriate one to show the data. Visualizations can be found in the [`/vis`](https://github.com/ibm-cds-labs/simple-data-vis/tree/master/vis) folder of the respository.  

| Visualization | Data schema | Attributes | Description |
|---|---|---|---|
| bar-chart | `[{ key: "", value: n }, ...]` | `tooltip` | Horizontal bar chart where each _key_ is represented by a horizontal bar whose length is determined by _value_. |
| pie-chart | `[{ key: "", value: n }, ...]` | <ul><li>`tooltip`</li><li>`donut`: true, to render as donut chart</li></ul> | A pie chart where each _key_ is represented by a slice of the pie. The size of the slice is a percentage of _value_ to the sum of all _values_. |
| bubble-chart | `[{ key: "", value: n }, ...]` | `tooltip` | Bubble chart where each _key_ is represented by a circle with radius determined by _value_. |
| grouped-bar-chart | `[{ key: "", value: { v1: n, v2: n, ...} }, ...]` | <ul><li>`tooltip`</li><li>`maxgroups`: number of _key_ groups to show per single chart. multiple charts created if more _keys_ exist</li></ul> | Bar chart grouped by specified _keys_ |
| stacked-bar-chart | `[{ key: "", value: { v1: n, v2: n, ...} }, ...]` |  | Bar chart stacked by specified _keys_ |
| range-bar-chart | `[{ key: "", value: { min: n, max: n, sum: n, count: n } }, ...]` | <ul><li>`tooltip`</li><li>`min`: minimum value for the x scale</li><li>`max`: maximum value for the x axis</li></ul> | Bar chart staggered according to specified _min_ and _max_ values |
| table-vis | `[{ field1: "", field2: "", ...}, ...]` |  `htmlcells`: true, if table cells should allow html content | Table with each item in the data represented by a row and the columns set to the fields of the items. |
| timeline | `[{ key: "", date: d, value: n }, ...]` | `scatter`: true, if data point should not be connected | Timeline where each _value_ is plotted against the corresponding _date_. |
| map-vis | `[{ key: "", geo: [long, lat], value: n }, ...]` | <ul><li>`tooltip`</li><li>`features`: [topojson](https://github.com/mbostock/topojson/wiki) features used for drawing the map</li></ul> | Map where each _value_ is plotted against the longitude and latitude as provided by _geo_. |
  
  
## More Info  
  
- [API](https://github.com/ibm-watson-data-lab/simple-data-vis/wiki/API)
- [Samples](https://github.com/ibm-watson-data-lab/simple-data-vis/wiki/Samples)

  