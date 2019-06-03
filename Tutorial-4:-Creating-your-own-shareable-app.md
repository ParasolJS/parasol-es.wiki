# Sharing your apps
Parasol apps were intended to be hosted on web pages (e.g., [https://github.com/ParasolJS/parasol](https://github.com/ParasolJS/parasol)) but that's not the only way you can visualize these apps online. In this tutorial, I'll show you how to use an online tool called [JSFiddle](https://jsfiddle.net/) makes developing and sharing apps (relatively) quick and painless.

## JSFiddle

There are some great tools which allow you to run code straight from your browser (e.g., [repl.it](https://repl.it/)). [JSFiddle](https://jsfiddle.net/) is one of those tools but made specifically for web development. When you open JSFiddle for the first time, your "fiddle" will have four blank panels. One for HTML, JavaScript, and CSS, and the last to show the resulting web application. If you want to save your fiddle, sign in if you have an account or sign up if you are a new user. 

![Blank JSFiddle](https://github.com/ParasolJS/parasol-es/blob/master/img/jsfiddle-blank.png)

## Recreating the app from Tutorial #3
As an example, we are going to reuse the code from Tutorial #3 to create our first fiddle. Copy and paste the following code into the HTML box in the top left box in your fiddle:
```html
<!-- Add title and metadata -->
<!doctype html>
<head>
    <meta content="text/html;charset=utf-8" http-equiv="Content-Type">
    <meta content="utf-8" http-equiv="encoding">
    <title>Tutorial #3</title>
</head>

<!-- Give it some style -->
<link rel="stylesheet" type="text/css" href="parasol.css">

<!-- Load dependencies -->
<script src="./lib/d3.v5.min.js"></script>
<script src="./parasol.standalone.js"></script>

<!-- Add content -->
<body>
  <button id="reset_brushes">Reset Brushes</button>
  <button id="keep_brushed">Keep Brushed Data</button>
  <button id="remove_brushed">Remove Brushed Data</button>

  <p>
    Adjust this slider to alter the transparency of the polylines for the first plot.
  </p>
  <input type="range" min="0" max="100" value="10" id="alpha">

  <div id="plot0" class="parcoords" style="height:200px; width:800px;"></div>
  <div id="plot1" class="parcoords" style="height:200px; width:800px;"></div>
  <div id="grid" class="slickgrid-container" style="height:500px; width:100%;"></div>
</body>

<!-- Create interactive plots and table -->
<script>
// create function to create visualize PC and data table
function visualize(data) {

  var cluster_vars = d3.keys(data[0]).filter(function(key) {
    return key !== 'name';
  });

  var ps = Parasol(data)('.parcoords')  // create Parasol object
            .attachGrid({container: '#grid'})  // attach data table
            .linked()  // link PC plots and data table together
            .cluster({k: 3, vars: cluster_vars, hidden: false})  
            .reorderable()  // dynamically reorderable axes

  ps.charts[0].alpha(0.1)  // adjust the opacity of the first plot

  // 1. Button: reset brushes
  d3.select('#reset_brushes').on('click', function() {
    ps.resetSelections('brushed')
  });

  // 2a. Button: keep brushed data
  d3.select('#keep_brushed').on('click', function() {
    ps.keepData('brushed')
  });

  // 2b. Button: remove brushed data
  d3.select('#remove_brushed').on('click', function() {
    ps.removeData('brushed')
  });

  // 3. Slider: adjust alpha (opacity)
  d3.select('#alpha').on('change', function() {
    ps.charts[0].alpha(this.value/100).render();  // update slider value
  });
}

var data = d3.csv('data/cars.csv')  // read in data
data.then(visualize)  // pass data into visualize() function
</script>
```

If you press the "Run" button in your browser now, things won't look quite right. Why is that? If you look at the top of the HTML code we load in JavaScript and CSS files with the following code:

```html
<!-- Give it some style -->
<link rel="stylesheet" type="text/css" href="parasol.css">

<!-- Load dependencies -->
<script src="./lib/d3.v5.min.js"></script>
<script src="./parasol.standalone.js"></script>
```

But there is no way for JSFiddle to locate these JavaScript or CSS files because it does not have access to the directories on our computer. Luckily, we can import these files from the Parasol GitHub repo and from D3's website. To do so, replace the above HTML with the following code:

```html
<!-- Give it some style -->
<link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/gh/ParasolJS/parasol-es/demo/parasol.css">

<!-- Load dependencies -->
<script src="https://d3js.org/d3.v5.min.js"></script>
<script src="https://cdn.jsdelivr.net/gh/ParasolJS/parasol-es/dist/parasol.standalone.js"></script>
```
> Sidenote: you can't just load a raw CSS or JavaScript file from GitHub (e.g., https://raw.githubusercontent.com/ParasolJS/parasol-es/master/demo/parasol.css) see [this StackOverflow thread](https://stackoverflow.com/questions/17341122/link-and-execute-external-javascript-file-hosted-on-github) about how to get around this.

Lastly, we need to change the line of code that reads in the ```car.csv``` file. To do so, replace this code: 

```html
var data = d3.csv('data/cars.csv')  // read in data
```

With this code (which imports the data from a URL): 

```html
var data = d3.csv("https://raw.githubusercontent.com/ParasolJS/parasol-es/master/demo/data/cars.csv")  // read in data
```

## Run and share your app
If you press the "Run" button, you should have a working Parasol app! That's pretty amazing stuff if you ask me. 

By saving your fiddle and you can provide it to anyone with access to the internet. For example, click the following link for [my JSFiddle for the complete Tutorial #3 code](https://jsfiddle.net/wraseman/vy3zg6dx/){target="_blank"} or [another Parasol app I made](https://jsfiddle.net/wraseman/pzuLw9hn/){target="_blank"}. 