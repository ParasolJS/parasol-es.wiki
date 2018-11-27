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
            .cluster({k: 3})
```

This code is <i>almost</i> correct. One problem: the cars data set includes one non-numeric variable - car names. The clustering algorithm only can work with <i>numeric</i> data. Therefore, we need to specify which variables are included. 

To do so, let's modify the code like this...

```javascript
  // returns an array of all variable strings in the data except for the variable 'name'
  var cluster_vars = d3.keys(data[0]).filter(function(key) {
    return key !== 'name';
  });

  var ps = Parasol(data)('.parcoords')  // create Parasol object
            .cluster({k: 3, vars: cluster_vars})
```

First, we must specify which attributes of the cars are considered in the clustering. Namely, we 