### Setting up the HTML
First your going to need all the files in the [dist](https://github.com/Jaloko/LightingEngine/tree/master/dist) folder to be put somewhere you can use them. I typically put them in a folder called 'js' within my project folder. They need to be referenced in the header of your HTML document.

```html
<html>
	<head>
		<script type="text/javascript" src="js/gl-matrix-min.js"></script>
		<script type="text/javascript" src="js/LightingEngine.min.js"></script>
```

Next you will need a separate javascript file where you can write your program using the Lighting Engine something like 'my-project.js' will be fine. It also needs to be referenced in the HTML document.

```html
		<script type="text/javascript" src="js/my-project.js"></script>
	</head>
```

You also need a canvas element so we have somewhere to draw to. Along with that we want our code to start on page load so its going to run an init function when the page loads.

```html
	<body onload="init();">
		<canvas id="canvas" width="1280" height="720"></canvas>
	</body>
</html>
```

Now we can begin with the javascript.

### Program initialization

In the my-project.js' file we created we need to get everything initialized. First the canvas element must be obtained and set to a variable so we can use it. Then we need to start the Lighting Engine with that canvas element.

```javascript
var canvas, le;

function init() {
	canvas = document.getElementById("canvas");
	le = new LightingEngine(canvas);
```

Before we initialize the engine with the [[init|init]] function we push to the engine what we want to be drawn (note you can create engine objects after the [[init|init]] function has been called). We are going to create a green pentagon and a red point [[light|Light]]. To do this we need a colour object with r, g, b, a values that range between 0 and 255. We parse that into the [[createPolygon|createPolygon]] function along with a bunch of other relevant parameters to create our green pentagon.

To create the red point [[light|Light]] we need to first set the engines [[light|Light]] colour. We do this with the [[setLightColour|setLightColour]] function. This is the same as before the r, g, b values need to range from 0 to 255. Lastly we create the point [[light|Light]].

```javascript
    var colour = { r: 0, g: 125, b: 0, a: 255 };
    le.createPolygon(100, 100, 5, 50, colour, true);
    le.setLightColour(255, 0, 0);
    le.createPointLight(200, 200);
```

Now the engines [[init|init]] function needs to be called. What this simply does is initialize webgl and the shaders. If we have created some [[polygons|Polygon]] and [[lights|Light]] it will also initialize the buffers and textures. Once this is done the engine is ready to draw to the canvas.

```javascript
	le.init();
```

To get the Lighting Engine to update and render we need a loop. So an update function is called which starts that loop. This finishes the programs init function.

```javascript
	update();
}

```

### The loop
The engine needs to be updated every frame so it makes sure things like shadow positions are in the right place. To do this we call the Lighting Engines [[update|update]] function. The Lighting Engine also needs to render every frame so to keep our code tidy we create a seperate render function in the program. This is called in the update function because it needs to be in the loop. To finish off our update function and to make sure it loops we call 'requestAnimationFrame(update)' which is just a recursive call to our update function.

```javascript
function update() {
	le.update();
	render();
	requestAnimationFrame(update);
}
```

Just like before for the Lighting Engine to render every frame the engines [[render|render]] function must be called. This is all that needs to be done here.

```javascript
function render() {
	le.render();
}
```
This is everything that is required to get started. From here it is very easy to modify the code to try and do different cool things with it!