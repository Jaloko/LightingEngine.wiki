### Description
The setClearColour function sets the colour that is used to clear the canvas element with based on the parameter values given to it. The canvas is cleared in the [[render|render]] function. The parameter values given to it should range from 0 to 255.
### Parameters
* r - amount of red in the colour
* g - amount of green in the colour
* b - amount of blue in the colour
* a - amount of alpha in the colour

### Returns
Void
### Code example
```Javascript
var r = 255;
var g = 255;
var b = 255;
var a = 255;

LightingEngine.setClearColour(r, g, b, a);
```