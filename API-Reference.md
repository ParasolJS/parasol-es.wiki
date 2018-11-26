## API Reference

The API documentation below is meant to give the user an idea of the features available in Parasol. For additional detail about API arguments, see [this documentation](TODO: add link to JSDoc verion) generated using [JSDoc](http://usejsdoc.org/).

<a name="parasol" href="#parasol">#</a> <b>Parasol</b>(<i>data</i>, <i>config</i>)(<i>selector</i>)

Set up a new Parasol object. The selector can also be a [d3 selection](https://github.com/d3/d3/wiki).

In an HTML script, create charts that we want to link together.
```html
// make a couple empty parallel coordinate charts of class "parcoords"
<body>
<div id="plot0" class="parcoords" style="height:200px; width:800px;"></div>
<div id="plot1" class="parcoords" style="height:200px; width:800px;"></div>
</body>
```
Then, use the following form to import data and bind the charts together into a Parasol object.
```javascript
d3.csv('data/cars.csv').then(function(data) {
  // create Parasol object
  var ps = Parasol(data)('.parcoords')
	  // can chain Parasol API here:
	  // for example,
	  .linked()
  )
```
The methods described below can be chained to a Parasol object in this manner.

<a name="attach_grid" href="#attach_grid">#</a> Parasol.<b>attachGrid</b>(<i>container</i>, <i>columns</i>, <i>options</i>)

To attach an interactive data table using <b>attachGrid()</b>, we  need to include the table in the HTML body:
```html
// allocate space for parallel coordinates and SlickGrid data table
<body>
<div id="plot0" class="parcoords" style="height:200px; width:800px;"></div>
<div id="plot1" class="parcoords" style="height:200px; width:800px;"></div>
<div id="grid" class="slickgrid-container" style="width:100%;height:500px;"> </div>
</body>
```
Like before, import the data, create Parasol object, and implement the Parasol API. Here, we demonstrate attaching the data table and linking it with the plots:
```javascript
d3.csv('data/cars.csv').then(function(data) {
  var ps = Parasol(data)('.parcoords')
	  .attachGrid({container: '#grid'})
	  .linked()
  )
```
<a name="cluster" href="#cluster">#</a> Parasol.<b>cluster</b>(<i>k</i>, <i>displayIDs</i>, <i>palette</i>, <i>vars</i>, <i>options</i>, <i>std</i>, <i>hidden</i>)

Use <i>k</i>-means clustering to partition similar groups of data.

The <i>palette</i> argument defaults to d3.schemeCategory10. For other color options, see the [Categorical](https://github.com/d3/d3-scale-chromatic#categorical) palettes from [d3-scale-chromatic](https://github.com/d3/d3-scale-chromatic).

Example usage:  
```javascript
// specify three clusters, display on first and second plots (zero-indexed)
Parasol.cluster({k: 3, displayIDs[0,1]});

// note, that if there are only two parallel coordinates plots, the follow code will be equivalent
Parasol.cluster({k: 3});
```
<a name="export_data" href="#export_data">#</a> Parasol.<b>exportData</b>(<i>selection</i>, <i>filename</i>)

Export selected data to new csv and download. If no filename is specified, the name will default to "parasol_data.csv".

<u>Note</u>: in Parasol, we used the word <i>selection</i> to any user action which selects a subset of the dataset, such as brushing and marking. This is not to be confused with a [d3 selection](https://github.com/d3/d3/wiki).

Example usage:  
```javascript
// export only brushed data
Parasol.exportData(selection = 'brushed', filename = 'filename1.csv');

// export only marked data
Parasol.exportData(selection = 'marked');  // filename will be 'parasol_data.csv'

// export both brushed and marked data
Parasol.exportData(selection = 'selected', filename = 'filename2.csv');

// export all data
Parasol.exportData(selection = 'all');  // filename will be 'parasol_data.csv'
```
<a name="update_grid" href="#update_grid">#</a> Parasol.<b>updateGrid</b>(<i>data</i>, <i>columns</i>)

Update data displayed in grid.

<a name="hide_axes" href="#hide_axes">#</a> Parasol.<b>hideAxes</b>(<i>partition</i>)

Hide a set of axes globally or from specific charts. See related <a href="#show_axes">Parasol.showAxes</a>.

```javascript
// hide the an axis called 'name' from all charts
Parasol.hideAxes(['name']);

// hide certain axes on specific charts using cars.csv data
var partition = {
    0: ['displacement (cc)'],  // hide one axis from the first chart
    1: ['cylinders', 'power (hp)']  // hide two axes from the second chart
}
Parasol.hideAxes(partition);
```
<a name="keep_data" href="#keep_data">#</a> Parasol.<b>keepData</b>(<i>selection</i>)

Keep only selected data on charts. See related <a href="#remove_data">Parasol.removeData</a>.

<a name="linked" href="#linked">#</a> Parasol.<b>linked</b>(<i>chartIDs</i>)

Link brush activity between user-specified charts and grid, if it exists. Defaults to linking all charts and grid.

<a name="remove_data" href="#remove_data">#</a> Parasol.<b>removeData</b>(<i>selection</i>)

Remove selected data on charts. See related <a href="#keep_data">Parasol.keepData</a>.

<a name="reset_selections" href="#reset_selections">#</a> Parasol.<b>resetSelections</b>(<i>selection</i>)

Reset selections (i.e. brushed or marked data).

<a name="set_axes_layout" href="#set_axes_layout">#</a> Parasol.<b>setAxesLayout</b>(<i>layout</i>)

Specify the structure (or layout) of the parallel coordinates plots.  
```javascript
// specify which variables (from cars.csv) appear on which chart
Parasol.setAxesLayout({
  0: ['displacement (cc)', 'power (hp)','0-60 mph (s)'],
  1: ['economy (mpg)', 'cylinders','weight (lb)']
})
```

<a name="show_axes" href="#show_axes">#</a> Parasol.<b>showAxes</b>(<i>partition</i>)

Show a set of axes once they have been hidden. See related <a href="#hide_axes">Parasol.hideAxes</a>.

<a name="weighted_sums" href="#weighted_sums">#</a> Parasol.<b>weightedSums</b>(<i>weights</i>, <i>displayIDs</i>, <i>norm</i>)

Compute individual aggregate scores for each solution based on user specified weights.

Example usage:
```javascript
  // setup weights (unspecified vars given weight = 0) for cars.csv data
  var weights = {
    "power (hp)": 0.8,
    "weight (lb)": 0.4,
    "0-60 mph (s)": 1
  };

  Parasol.weightedSums({ weights: weights })
```