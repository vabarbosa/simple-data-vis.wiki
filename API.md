  

- [Visualization with HTML Data Attribute](#htmlvis)
- [Visualization with JavaScript](#jsvis)
- [API](#visapi)

<a href="#htmlvis" name="htmlvis"> </a>
## Visualization with HTML Data Attribute  

Visualizations can be rendered directly from HTML tags by providing specific HTML data attributes. See the [API](#api) and [visualization](https://github.com/ibm-watson-data-lab/simple-data-vis/wiki/Visualizations) documentation for more info.

Examples:

- __Bar Chart__ from Local __CouchDB__ view  

	__HTML__  

	```html
	<div data-vis-type="bar-chart"
		data-vis="http://127.0.0.1:5984/mycouchdatabase/_design/mydesigndoc/_view/myviewname?group=true"></div>
	```

- __Pie Chart__ from __Cloudant__ view (with callback when clicking on a pie chart segment)

	__HTML__  
	
	```html
	<div data-vis-type="pie-chart"
		data-vis="https://apikey:password@myaccount.cloudant.com/mycloudantdb/_design/mydesigndoc/_view/myviewname?reduce=true&group=true"
		data-onclick="pieClicked"></div>
	```  
	
	__JS__  
	
	```js
	function pieClicked(d) {
		console.log(d, 'has been clicked')
	}
	```
	
- __Bubble Chart__ from __Simple Search Service__ API (with callback to modify/transform initial data)

	__HTML__
	
	```html
	<div data-vis-type="bubble-chart"
	  data-vis="http://my-simple-search.mybluemix.net/search?q=*:*"
	  data-vis-ondata="searchResponse"></div>
	```  
	
	__JS__
	
	```js
	function searchResponse(data) {
	  var modifieddata = []
	  for (var g in data.counts.rating) {
	    modifieddata.push({ key: g, value: data.counts.rating[g] })
	  }
	  modifieddata.sort(function(a, b) { return a.value > b.value })
	  return modifieddata
	}
	```

<a href="#jsvis" name="jsvis"> </a>
## Visualization with JavaScript 

Visualizations can be initiated with JavaScript and rendered in provided node (CSS selector). See the [API](#api) and [visualization](https://github.com/ibm-watson-data-lab/simple-data-vis/wiki/Visualizations) documentation for more info.

Examples:

- __Bar Chart__ from Local __CouchDB__ view

	__HTML__
	
	```html
	<div class="datavischart"></div>
	```
	
	__JS__
	
	```js
	SimpleDataVis('http://127.0.0.1:5984/mycouchdatabase/_design/mydesigndoc/_view/myviewname?group=true')
	  .attr('type', 'bar-chart')
	  .render('.datavischart')
```

- __Pie Chart__ from __Cloudant__ view (with callback when clicking on a pie chart segment)

	__HTML__
	
	```html
	<div class="datavischart"></div>
	```
	
	__JS__
	
	```js
	SimpleDataVis('https://apikey:password@myaccount.cloudant.com/mycloudantdb/_design/mydesigndoc/_view/myviewname?reduce=true&group=true')
		.attr('type', 'pie-chart')
		.on('click', function(d) {
			console.log(d, 'has been clicked')
		})
		.render('.datavischart')
	```
	
- __Bubble Chart__ from __Simple Search Service__ API (with callback to modify/transform initial data)

	__HTML__
	
	```html
	<div class="datavischart"></div>
	```  
	
	__JS__
	
	```js
	function searchResponse(data) {
	  var modifieddata = []
	  for (var g in data.counts.rating) {
	    modifieddata.push({ key: g, value: data.counts.rating[g] })
	  }
	  modifieddata.sort(function(a, b) { return a.value > b.value })
	  return modifieddata
	}
	
	SimpleDataVis('http://my-simple-search.mybluemix.net/search?q=*:*')
		.attr('type', 'bubble-chart')
		.on('data', searchResponse)
		.render('.datavischart')
	```
	
- __Range Bar Chart__ from __JSON Array__ (with server-side rendering)  
	
	__Node.js__
	
	```js
	
	var rangedata = [
	    { 'key': 'Openness', 'value': { 'max': 0.775234103203, 'min': 0.77354580164 } },
	    { 'key': 'Conscientiousness', 'value': { 'min': 0.716913402081, 'max': 0.735594511032 } },
	    { 'key': 'Extraversion', 'value': { 'min': 0.58776807785, 'max': 0.642059385777 } },
	    { 'key': 'Agreeableness', 'value': { 'min': 0.757775902748, 'max': 0.822334706783 } },
	    { 'key': 'Emotional', 'value': { 'min': 0.564635515213, 'max': 0.583389163017 } }
	]
	
	app.get('/rangechart', function (req, res) {
		SimpleDataVis(rangedata)
			.attr('type', 'range-bar-chart')
			.on('end', function (data, selection) {
				res.setHeader('Content-Type', 'image/svg+xml')
				var svghtml = selection.node().outerHTML
				res.send(svghtml)
			})
			.render(null)
	})
	
	
	```
  
  
<a href="#visapi" name="visapi"> </a>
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
  