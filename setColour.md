### Description
The setColour function sets the light colour based on the parameter values given to it. The values for each parameter should range from 0 to 255.
### Parameters
* r - amount of red in the colour
* g - amount of green in the colour
* b - amount of blue in the colour

### Returns
Void
### Code example
```Javascript
var index = 0;
var r = 255, g = 255, b = 255;
var light = LightingEngine.getLight(index);

light.setColour(r, g, b);
```