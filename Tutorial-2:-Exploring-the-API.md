Once you create a simple application (like we did in the first tutorial), its easy to customize it using the Parasol API. In this tutorial, we will do just that. Specifically, you will learn how to:
- Perform clustering analysis
- Make axes dynamically reorderable
- Adjust polyline transparency
- Apply curve bundling 

Let's get started! Navigate to ```parasol/demo``` and open ```tutorial-2.html``` in your favorite text editor. It is basically the same as the finished product from Tutorial 1. For this tutorial, we will strictly focus on the JavaScript part of the HTML document. That means the code between ```<script>``` and ```</script>``` at the end of the document. 

## 1. Clustering

Clustering is an unsupervised learning technique that groups similar data together. <i>k</i>-means clustering is one of the most common algorithms used for such an analysis and is the one used in the ```.cluster()``` method in Parasol. So far, we've been plotting data from a data set about the characteristics of cars (```cars.csv```). Let's cluster these cars into three different groups (i.e., k=3). To do so, we can just chain ```.cluster({k: 3})``` to our Parasol object: 

```javascript
  var ps = Parasol(data)('.parcoords')  // create Parasol object
            .attachGrid({container: '#grid'})  // attach data table
            .linked()  // link PC plots and data table together
            .cluster({k: 3})
```

This code is <i>almost</i> correct. One problem. The cars data set includes a non-numeric variable: car names. The clustering algorithm only can work with numeric data. Therefore, we need to specify which variables are included. 

To do so, let's modify the code like this...

```javascript
  // returns an array of all variable strings in the data except for the variable 'name'
  var cluster_vars = d3.keys(data[0]).filter(function(key) {
    return key !== 'name';
  });

  var ps = Parasol(data)('.parcoords')  // create Parasol object
            .attachGrid({container: '#grid'})  // attach data table
            .linked()  // link PC plots and data table together
            .cluster({k: 3, vars: cluster_vars})
```

Like we did in the first tutorial, navigate to the ```parasol``` directory in the command line and enter 
```npm run dev``` to pull up the links to Parasol web applications. Click on <b>Tutorial 2</b> to see your 
progress. 

You'll notice that the parallel coordinates plots are now colored based on the clusters and that a new column has been added to the data table. If you would like, you can include the clusters in the parallel coordinates plots with this simple edit: 
```javascript
.cluster({k: 3, vars: cluster_vars, hidden: false})
```
Right now, there is a bug which makes it impossible to brush the cluster axis but that should be fixed soon!

## 2. Reorderable axes

One major criticism of parallel coordinates is that the audience can only examine pairwise comparisons between adjacent axes. This means that the layout of the axes dictates the insights revealed to the audience. However, this problem can be resolved by making axes dynamically reorderable. This allows the audience to examine any possible pairwise comparison of variables. And implementing it is easy! Just chain 
```javascript
.reorderable()
``` 
to the Parasol object. Now, if you save and refresh the browser, you can click on the title of any axis and drag it anywhere you'd like. 

This ```.reorderable()``` comes from the [Parcoords library](https://github.com/BigFatDog/parcoords-es). We've made Parasol wrapper functions for Parcoords methods so that they can be applied the same way that Parasol methods are used. When applied to a Parasol object, these methods affect all plots associated with that object. 

## 3. Transparency

But you can also apply these Parcoords methods to individual plots too. For instance, if you want to change the transparency of a plot you'd use the ```.alpha()``` method. To alter the transparency of the first plot (or chart), add the following code:
```javascript
// since JavaScript is zero-indexed, the first plot is index 0
ps.charts[0].alpha(0.1)
```

For a list of more Parcoords methods supported by the Parasol API, check out the API Reference page. 

And that's it! You've finished the second Parasol tutorial. In the next tutorial, we will learn how interactive buttons and sliders can be used to add the final touches to a Parasol app. 


