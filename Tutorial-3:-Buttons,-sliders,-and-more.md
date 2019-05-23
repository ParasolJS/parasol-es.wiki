In the first two tutorials, you've learned how to create plots and data tables using the Parasol API. In this tutorial, you will learn how to add interactive buttons and sliders to implement other aspects of the API and improve the user experience. Specifically, you will add:
- Add a button to reset brushes
- Add a button to keep/remove brushed data from plot
- Add a slider to alter transparency

To view your Parasol app from this tutorial, open the terminal, navigate to the ```parasol-es``` directory, and enter ```npm run dev```. This will open a webpage of Parasol applications. Click on **Tutorial 3** to view the app from this tutorial. When you make changes to the source code (i.e., ```parasol-es/demo/tutorial.html```), make sure you save them in your text editor and refresh the browser to see the results. 

## 1. Button: Reset brushes

We learned in the first tutorial that you can add and remove brushes with a couple clicks. However, if you end up using several brushes, it would be nice if there was a button that could reset every brush instead of removing them individually. 

To add this feature, we need to create the button and add the reset functionality. Let's start by adding the button by including the following code between the ```<body>``` tags in ```tutorial-3.html``` within ```parasol-es/demo```: 

```html
<button id="reset_brushes">Reset Brushes</button>
```
Right now, you can click on the button all you want, but it doesn't actually <i>do</i> anything. 

To activate the button, add the following code right below ```ps.charts[0].alpha(0.1)```:

```javascript
// Button: reset brushes
d3.select('#reset_brushes').on('click', function() {
  ps.resetSelections('brushed')
});
```
Congrats! You're first interactive control is up and running. Let's make a couple more buttons. 

## 2. Buttons: Keep/remove data 
A couple useful methods for data manipulation in the Parasol API include ```.keepData()``` and ```.removeData()```. Unlike brushing, which only temporarily hides data from the plot, these functions remove the data more permanently from the visualization. In this example, we show how we can create a button that the user can click to keep or remove brushed data. 

Just like before, we can add these buttons in the HTML ```<body>```: 
```html
<button id="keep_brushed">Keep Brushed Data</button>
<button id="remove_brushed">Remove Brushed Data</button>
```

To activate these buttons, we can add the next few lines below the reset button code:
```javascript
// 2a. Button: keep brushed data
d3.select('#keep_brushed').on('click', function() {
  ps.keepData('brushed')
});

// 2b. Button: remove brushed data
d3.select('#remove_brushed').on('click', function() {
  ps.removeData('brushed')
});
```

## 3. Slider: adjust alpha (opacity)

We learned in the last tutorial that you can adjust the opacity of lines using the ```.alpha()``` method from the API.
But hardcoding this value makes it in accessible. By linking an interactive slider to the input to ```.alpha()```, the user can fine tune this value. Let's see how its done!

First, add a description of the slider and the slider itself to the HTML ```<body>```: 
```html
<p>
  Adjust this slider to alter the opacity of the polylines for the first plot.
</p>
<input type="range" min="0" max="100" value="10" id="alpha">
```
Since the range of alpha is fixed between 0 and 1, we use 0 to 100 for the slider (this type of slider only takes integers) and we will divide this input by 100 to get the proper range like this: 

```javascript
d3.select('#alpha').on('change', function() {
  ps.charts[0].alpha(this.value/100).render();  // update slider value
}); 
```
If you want the slider to change to opacity of both plots, just remove ```.charts[0]```:
```javascript
d3.select('#alpha').on('change', function() {
  ps.alpha(this.value/100).render();  // update slider value
}); 
```
<b>Nice work!</b> You've completed the first three Parasol tutorials. For more ideas about how to create Parasol applications, check out the other examples provided in the ```parasol-es/demo``` directory.  