Parasol builds off the work of [Syntagmatic's Parcoords library](https://github.com/syntagmatic/parallel-coordinates) and [BigFatDog's ES6 module of Parcoords](https://github.com/BigFatDog/parcoords-es). To allow users to conveniently access the Parcoords API while using Parasol, we've created a Parcoords wrapper that seamlessly integrates with the Parasol API. Simply chain any of the following Parcoords methods to a Parasol object just like you would with the Parasol API:
-   alpha()
-   alphaOnBrushed()
-   brushedColor()
-   brushReset()
-   bundleDimension()
-   bundlingStrength()
-   color()
-   composite()
-   dimensions()
-   flipAxes()
-   render()
-   reorderable()
-   scale()
-   shadows()
-   smoothness()
-   unhighlight()
-   unmark()

<b> For additional information on these methods, check out the API references listed at the Parcoords libraries above! </b>

## Examples
To alter <u>all charts</u> simultaneously, simply chain the Parcoords API to a Parasol object:
```javascript
Parasol.alpha(0.2)  // alter transparency
    .reorderable()  // make axes dynamically reorderable
    .color('#03719c')  // specify color
    .shadows()  // add white shadows so text is more readable
    .brushedColor('#fc5a50')  // color when brushed
    .render();  // render plot
```
You can also access each chart of a Parasol object <u>individually</u> using <b>charts</b>. For instance:
```javascript
Parasol.charts[0]  // expose the first Parcoords chart within the Parasol object (zero-indexed)
  .reorderable().shadows().render();  // make chart reorderable with shadows
Parasol.charts[1]  // expose the second Parcoords chart
  .color("rgba(128,0,128,0.3)").alpha(0.6).render();  // make plot transparent purple
```
To use the <i>bundling</i> features of Parcoords, you must also include slyvester.js in your HTML document. For instance, by using the file structure in this repo...
```html
<script src="./lib/slyvester.js"></script>
```
After including slyvester.js, you can bundle away!
```javascript
Parasol.bundleDimension('cylinders')  // bundle based on number of cylinders (cars.csv)
    .bundlingStrength(0.4)  // strength of bundles
    .smoothness(0.2)  // using Bezier curvers instead of linear polylines
```

