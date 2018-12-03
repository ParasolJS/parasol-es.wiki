Welcome to your first Parasol tutorial! This tutorial will walk you through making your first Parasol application. In the process, you will learn how to:
- Create a web page by editing an HTML document
- Import data and create a Parasol object
- Create linked, interactive plots and data tables

## Install npm
To use Parasol, you must first [install npm](https://www.npmjs.com/get-npm)
(Node Package Manager) on your machine. npm hosts open source packages which
can be freely used by JavaScript developers. Parasol and packages on which it
depends, are hosted on npm.

## Download Parasol
Navigate to the [Parasol GitHub page](https://github.com/joshhjacobson/parasol)
and click on the <b>Clone or download</b>. If you are familiar with
[GitHub Desktop](https://desktop.github.com/) choose that option.
If not, no problem, just choose <b>Download ZIP</b> and unzip the folder once it is
finished downloading.

Once you have downloaded Parasol, navigate to the ```parasol``` folder. It should contain the following directories:

- demo
- dist
- images
- node_modules
- src  

We'll just focus on the ```demo``` directory for this tutorial.

## 3. HTML: Create your webpage

Open ```tutorial-1.html``` within the ```demo``` directory using your favorite text editor (e.g., [Notepad++](https://notepad-plus-plus.org/), [Atom](https://atom.io/)). This is an HTML (hypertext markup language) file. With HTML code, developers can design the form and function of a web page with the help of CSS (cascading styling sheets) and a bit of JavaScript. And using HTML allows you to customize the look and feel of the app without having to write much code.

It sounds complicated, but its not too bad. We'll take you through it step by step. The tutorial-1.html file is empty at first, with some comments included to show you which parts of the file you'll eventually fill in. 

First let's add the title to the HTML document.

### 1. Add title and metadata
At the top of the file, add the following code:
```html
<!doctype html>  
<head>  
    <meta content="text/html;charset=utf-8" http-equiv="Content-Type">
    <meta content="utf-8" http-equiv="encoding">
    <title>Tutorial #1</title>  
</head>
```

This is pretty boilerplate code which defines HTML metadata and the title of the webpage. You can change the title from "Tutorial #1" to whatever you'd like.

### 2. Give it some style
Next, let's specify the style of the webpage. In web development, it is often
best practices to create a CSS file which specifies
the coloring, formatting, font, size, etc. of your webpage. That way, you can
reuse CSS files across similar web pages. Don't worry, you won't have to create
your own, we've already done the heavy lifting. Add the following code to your
script to call the CSS files we've created for Parasol apps:

```html
<link rel="stylesheet" type="text/css" href="parasol.css">
<link rel="stylesheet" type="text/css" href="style.css">
```

### 3. Load dependencies
To use Parasol, add these two lines below the rest of your code:

```html
<script src="lib/d3.v5.min.js"></script>
<script src="parasol.standalone.js"></script>
```

The first line (below) allows you to import Parasol to create interactive,
linked parallel coordinate plots. In the second line, we import D3 (data-
driven documents). Although D3 is very powerful, here, we are just using to
import some data.

### 4. Add content
Now, we get to the good part, actually adding content--like text, plots, and data tables--to the web page. Note that the HTML <body> tag begins the content of the page, and the </body> tag ends it. So if you want to put more content than in this tutorial, you just need to have that content in between the body tags.

For this example, we'll just provide a description of the application and allocate space for two parallel coordinate plots and a data table.

Add the following code to do so:

```html
<body>
  A simple Parasol application. 
  <div id="plot0" class="parcoords" style="height:200px; width:800px;"></div>
  <div id="plot1" class="parcoords" style="height:200px; width:800px;"></div>
  <div id="grid" class="slickgrid-container" style="height:500px; width:100%;"></div>
</body>
```

Notice that we use ```<div>``` tags to divide up the web page. By specifying ids and classes and defining styles for different divs, its easy to edit their form and function. Right now, these divs are empty, but we can use Parasol to bring them to life.  

### 5. Create the interactive plots
Last, we get to put the magic of Parasol to work! Here we are actually going to write the code that creates our specific Parasol visualizations.

First, we need to define a function to visualize the data. The function below called ```visualize()``` takes in some data as an argument. Then, it passes that data into the ```Parasol()``` function which populates the two "parcoords" divs with parallel coordinates.

```html
<script>
function visualize(data) {
  var ps = Parasol(data)('.parcoords')  // create Parasol object
}

var data = d3.csv('data/cars.csv')  // read in data
data.then(visualize)  // pass data into visualize() function
</script>
```

Alternatively, you can write the same code more compactly like this...

```html
<script>
  d3.csv('data/cars.csv').then(function(data) {  // read in data and pass to function
    var ps = Parasol(data)('.parcoords')  // create Parasol object
  })
</script>
```

Just use whatever version makes the most sense to you! 

### 6. Editing the application

Now let's take a look at our app. Using the command line, navigate to the 'parasol'
directory. Once you're there, enter the following code:

1. Establish npm environment and dependencies
```
npm install
```
2. Compile any changes to source (src) files
```
npm run build
```
3. Test code and view demos in live browser (internal server will be launched, hosting all demos at localhost:3004)
```
npm run dev
```
This will pull up a web page on one of your browsers with the headers <b>Demo</b>, <b>Paper Examples</b>,
and <b>Tutorials</b> with a bunch of links. Click on the <i>Tutorial 1</i> link--that's where you will
find your Parasol application. Voila! Your app should look like this.

![tutorial_figure-1](https://github.com/joshhjacobson/parasol/blob/master/images/tutorial-1_fig-1.PNG)

If it doesn't look right, open the JavaScript console (check out [this link](https://webmasters.stackexchange.com/questions/8525/how-do-i-open-the-javascript-console-in-different-browsers) about how)
to see if you have any errors that you need to fix. If you do have an error, simply correct it in your
text editor, save it, and refresh the web page.

Once your application is up and running, click and drag on any axis to create a brush.
To remove a brush, click anywhere on the axis outside the brushed region.

![tutorial_figure-2](https://github.com/joshhjacobson/parasol/blob/master/images/tutorial-1_fig-2.PNG)

Brushing is fun, but we can do more than that!

To add an interactive data table and link the plots and tables together, chain the
```.attachGrid()``` and ```.linked()``` methods to Parasol object in your code.

```javascript
    var ps = Parasol(data)('.parcoords')  // create Parasol object
      .attachGrid({container: '#grid'})  // attach data table
      .linked()  // link PC plots and data table together
```
Combined with the rest of the JavaScript, you code should look like this...
```html
<script>
// create function to create visualize PC and data table
function visualize(data) {
  var ps = Parasol(data)('.parcoords')  // create Parasol object
            .attachGrid({container: '#grid'})  // attach data table
            .linked()  // link PC plots and data table together
            // add additional Parasol API below
}

var data = d3.csv('data/cars.csv')  // read in data
data.then(visualize)  // pass data into visualize() function
</script>
```

Or, if you prefer the more compact notation...
```html
<script>
// create function to create visualize PC and data table
d3.csv('data/cars.csv').then(function(data) {  // read in data and pass to function
  var ps = Parasol(data)('.parcoords')  // create Parasol object
            .attachGrid({container: '#grid'})  // attach data table
            .linked()  // link PC plots and data table together
            // add additional Parasol API below
})
</script>
```

Save your changes in the text editor and refresh the page. You should see that a
table has appeared. If you mouse over any row, you'll notice that a single polyline
will be highlighted in the plots above. If you check the boxes on the table, you
can mark that polyline. 

![tutorial_figure-3](https://github.com/joshhjacobson/parasol/blob/master/images/tutorial-1_fig-3.PNG)

To unmark, just uncheck that box. And if you brush on either
plot, you'll notice that those changes are reflected in both plots and the data
table is updated accordingly. Cool!

If couldn't get your application working quite right, make sure your code is correct. We've included a second tutorial called <b>Tutorial 1 (completed)</b> so you can see what the finished product should look like. Within the ```demo``` directory, you can check out the code in your text editor by opening ```tutorial-1_completed.html```.

Well that's it for your first Parasol application. Congrats for finishing! In the next tutorial, we'll
continue to explore the Parasol API. 