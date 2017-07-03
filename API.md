
## API

### attr(_name_, [_value_])  

Get or set attributes.

__name__ - (_Required_) the name of the attribute/option to set or get  
__value__ - (_Optional_) if omitted the current value of the attribute is returned. If set to `null` the attribute is removed. Otherwise the attribute is set to the specified value.

Current set of available attributes include:

| JavaScript name | HTML data attribute | Type | Description |
|---|---|---|---|
| `type` | `data-vis-type` | string | the [visualization]((https://github.com/ibm-watson-data-lab/simple-data-vis/wiki/Visualizations)) to render (e.g., _bar-chart_, _bubble-chart_, etc.) |
| `tooltip` | `data-vis-tooltip` | string or function | the message or a function that returns the message to be dislayed when hovering over a specific areas of the visualization (based on the [visualization]((https://github.com/ibm-watson-data-lab/simple-data-vis/wiki/Visualizations))). Examples: <br/> `dataVis.attr('tooltip', 'Nothing to see here')` <br/> `dataVis.attr('tooltip', function(d) { return d.key })`  

### on(_type_, _callback_)

Set the callback functions.

__type__ - (_Required_) the callback type to set (i.e., _data_, _end_, _fail_)  
__value__ - (_Required_) if omitted the callback is returned. If set to `null` the callback is removed. Otherwise the callback is set to the specified value.

For example:

```js
// insert HTML link in the data
var datawithlink = function(data) {
	return data.map(function(d) {
		d.link = '<a href="' + d.key + '">' + d.value + '</a>'
		return d
	});
}

// create a table-vis with HTML enabled cells, making the inserted links clickable
SimpleDataVis(URL_or_JSONArray)
	.attr('type', 'table-vis')
	.attr('htmlcells', true)
	.on('data', datawithlink)
	.render('#dataTableWrapper')
```

```js
// create a bar-chart, displaying only first ten results
SimpleDataVis(URL_or_JSONArray)
	.attr('type', 'bar-chart')
	.on('data', function(data) { return data.slice(0, 10)})
	.render('#firstTenWrapper')
```

Available callbacks include:

| JavaScript type | HTML data attribute | Type | Callback Arguments | Description |
|---|---|---|---|---|
| `start` | `data-vis-onstart` | string or function | `dataUrl` - the url that will be used to retrieve the data | _Optional_ - called when data is about to be retrieved |
| `data` | `data-vis-ondata` | string or function | `data` - the data that was retrieved | _Optional_ - called when data has been retrieved but before rendering begins. This callback can be used to transform the data before it is rendered. |
| `end` | `data-vis-onend` |  string or function | | _Optional_ - called when data visualization completes. |
| `fail` | `data-vis-onfail` | string or function | `error` - the error message | _Optional_ - called when data retrieval fails or data visualization fails. |
| `click` | `data-vis-onclick` | string or function | `selection` - the selection that was clicked | _Optional_ - called when specific elements of the visualization is clicked |  

### render(_selector_)

Render the visualization within the HTML DOM defined by the given CSS selector. Any `svg` elements within the selector DOM will be replaced.

### init()

Visualization is automatically performed when the DOM is successfully processed. In addition, it can also be triggered programmatically to reinspect and reinitiate the DOM elements.
	
```js
SimpleDataVis.init()
```  
  
## More Info  
  
- [Visualizations](https://github.com/ibm-watson-data-lab/simple-data-vis/wiki/Visualizations)
- [Samples](https://github.com/ibm-watson-data-lab/simple-data-vis/wiki/Samples)
  