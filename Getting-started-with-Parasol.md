Located in /Parasol/tutorials

# Creating your first Parasol web application
author: William Raseman

This tutorial will show you how to make an interactive webpage to support
multi-objective decision making. Specifically, in this tutorial, we will
develop an app that allows users to explore a water resources planning
problem known as LRGV (Lower Rio Grand Valley). This problem was originally
described in:

*Kasprzyk, J. R., P. M. Reed, B. R. Kirsch, and G. W. Characklis. “Managing
Population and Drought Risks Using Many-Objective Water Portfolio Planning
under Uncertainty.” Water Resources Research 45, no. 12 (December 1, 2009):
W12401. https://doi.org/10.1029/2009WR008121.*

We use a modified version of this problem and the resulting dataset as
described in:

*Clarkin, Timothy, William Raseman, Joseph Kasprzyk, and Jonathon D. Herman.
“Diagnostic Assessment of Preference Constraints for Simulation Optimization
in Water Resources.” Journal of Water Resources Planning and Management 144,
no. 8 (August 1, 2018): 04018036.
https://doi.org/10.1061/(ASCE)WR.1943-5452.0000940.*

## 1. Install npm
To use Parasol, you must first [install npm](https://www.npmjs.com/get-npm)
(Node Package Manager) on your machine. npm hosts open source packages which
can be freely used by JavaScript developers. Parasol and packages on which it
depends, are hosted on npm.

## 2. Download Parasol
Navigate to the [Parasol GitHub page](https://github.com/joshhjacobson/parasol)
and click on the "Clone or download". If you are familiar with
[GitHub Desktop](https://desktop.github.com/) choose that option.
If not, no problem, just choose "Download ZIP" and unzip the folder once it is
finished downloading.

Once you have Parasol on your computer, navigate to folder that contains the
code. It should contain the following directories:

- demo
- dist
- node_modules
- src  

Let's just focus on the /demo directory for this tutorial!

## 3. HTML: Create your webpage

Create a new file called ```test.html``` and put it inside the /demo directory.

### Add title and metadata
At the top of the file, add the following code:

```html
<!doctype html>  // instruction to the web browser about version of HTML
<head>  // HTML metadata
    <meta content="text/html;charset=utf-8" http-equiv="Content-Type">
    <meta content="utf-8" http-equiv="encoding">
    <title>Test Example</title>  // title for webpage
</head>
```

This is pretty boilerplate code which defines HTML metadata and the title of
the webpage. You can change the title from "Test Example" to whatever you'd
like.

### Give it some style
Next, let's specify the style of the webpage. In web development, it is often
best practices to create a CSS (Cascade Styling Sheets) file which specifies
the coloring, formatting, font, size, etc. of your webpage. That way, you can
reuse CSS files across similar web pages. Don't worry, you won't have to create
your own, we've already done the heavy lifting. Add the following code to your
script to call the CSS files we've created for Parasol apps:

```html
<link rel="stylesheet" type="text/css" href="parasol.css">
```

If you are interested in taking a look, these CSS files are located in
/dist/parcoords.css and /demo/style.css.

### Load Parasol
To use Parasol, add these two lines below the rest of your code:

```html
<script src="./lib/d3.v5.min.js"></script>
<script src="./parasol.standalone.js"></script>
```

The first line (below) allows you to import Parasol to create interactive,
linked parallel coordinate plots. In the second line, we import D3 (data-
driven documents). Although D3 is very powerful, here, we are just using to
import some data.

### Add content
Now, we get to the good part, actually adding content--like text, buttons, and plots--to the web page. For this example, we'll just provide a description of
the Lower Rio Grand Valley (LRGV) dataset, a button to reset brushes (which
allow user to interactively filter data), and two parallel coordinate plots:
one for the planning objectives and the other for the decisions.

Add the following code to do so:

```html
<body>
<p>This interactive visualization tool was created using
[Parasol](https://github.com/joshhjacobson/parasol and allows users to explore
the water resources planning problem known as LRGV (Lower Rio Grand Valley).
This problem was originally described in "Kasprzyk, J. R., P. M. Reed, B. R.
Kirsch, and G. W. Characklis. “Managing Population and Drought Risks Using Many-Objective Water Portfolio Planning under Uncertainty.” Water Resources Research 45, no. 12 (December 1, 2009): W12401. https://doi.org/10.1029/2009WR008121.". Here
we use a modified version of this problem and the resulting dataset as described in
"Clarkin, Timothy, William Raseman, Joseph Kasprzyk, and Jonathon D. Herman.
“Diagnostic Assessment of Preference Constraints for Simulation Optimization
in Water Resources.” Journal of Water Resources Planning and Management 144,
no. 8 (August 1, 2018): 04018036.
https://doi.org/10.1061/(ASCE)WR.1943-5452.0000940."</p>
<p><button id="reset_brushes">Reset Brushes</button></p>
<div id="plot01" class="parcoords" style="height:200px; width:100%;"></div>
<div id="plot02" class="parcoords" style="height:200px; width:100%;"></div>
</body>
```

### Create the interactive plots
Last, we get to put the magic of Parasol to work! Adding this next section of
code loads the

```html
<script>
d3.csv('data/lrgv.csv').then(function(data) {  // load the LRGV dataset
  // initialize Parasol object
  var ps = Parasol(data)('.parcoords')
    .cluster(hidden=true)  // apply k-means clustering to color the data
    .attachGrid();  // link interactive grid to parallel coordinate plots

  // add data and render each chart
  ps.charts.forEach(
    (pc) => {  // in this part, we can change each plot individually.
      pc
        .reorderable()  // make plot interactively reorderable
        .render()  // render the plots
        .updateAxes();
    }
  )
});
</script>
```
