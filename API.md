  
### attr(_name_, [_value_])  

Get or set attributes.

__name__ - (_Required_) the name of the attribute/option to set or get  
__value__ - (_Optional_) if omitted the current value of the attribute is returned. If set to `null` the attribute is removed. Otherwise the attribute is set to the specified value.

Current set of attributes include:

| Name | Type | HTML data attribute | Description |
|---|---|---|---|
| type | string | `data-vis-type` | the visualization to render (e.g., _bar-chart_, _bubble-chart_, etc.) |
| tooltip | string or function | `data-vis-tooltip` | the message or a function that returns the message to be dislayed when hovering over a specific areas of the visualization (based on the visualization). Examples: <br/> `dataVis.attr('tooltip', 'Nothing to see here')` <br/> `dataVis.attr('tooltip', function(d) { return d.key })`  

### on(_type_, _callback_)

Set the callback functions.

__type__ - (_Required_) the callback type to set (i.e., _data_, _end_, _fail_)  
__value__ - (_Required_) if omitted the callback is returned. If set to `null` the callback is removed. Otherwise the callback is set to the specified value.

For example:

```
// insert HTML link in the data
var datawithlink = function(data) {
	return data.map(function(d) {
		d.link = '<a href="' + d.key + '">' + d.value + '</a>';
		return d;
	});
}

// create a table-vis with HTML enabled cells, making the inserted links clickable
var tableVis = new SimpleDataVis(dataUrl);
tableVis
	.attr('type', 'table-vis')
	.attr('htmlcells', true)
	.on('data', datawithlink)
	.render('#dataTableWrapper');
```

```
// create a bar-chart, displaying only first ten results
var barChart = new SimpleDataVis(dataUrl);
barChart
	.attr('type', 'bar-chart')
	.on('data', function(data) { return data.slice(0, 10)})
	.render('#firstTenWrapper');
```

Available callbacks include:

| Name | Type | HTML data attribute | Callback Arguments | Description |
|---|---|---|---|---|
| start | string or function | `data-vis-onstart` | `dataUrl` - the url that will be used to retrieve the data | _Optional_ - called when data is about to be retrieved |
| data | string or function | `data-vis-ondata` | `data` - the data that was retrieved | _Optional_ - called when data has been retrieved but before rendering begins. This callback can be used to transform the data before it is rendered. |
| end | string or function | `data-vis-onend` |  | _Optional_ - called when data visualization completes. |
| fail | string or function | `data-vis-onfail` | `error` - the error message | _Optional_ - called when data retrieval fails or data visualization fails. |  

### render(selector)

Render the visualization within the HTML DOM defined by the given CSS selector. Any `svg` elements within the selector DOM will be replaced.

### init()

Visualization is automatically performed when the DOM is successfully processed. In addition, it can also be triggered programmatically to reinspect and reinitiate the DOM elements.
	
```
SimpleDataVis.init();
```  
