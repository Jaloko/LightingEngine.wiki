### Description
The resize function resizes the canvas and updates the webgl viewport and orthographic projection based on the parameter values given to it. Already created [[polygons|Polygon]] and [[lights|Light]] will not scale with this resize function, they will stay the same size.
### Parameters
* width - width to resize the canvas to
* height - height to resize the canvas to

### Returns
Void
### Code example
```Javascript
var width = 1280, height = 720;

LightingEngine.resize(width, height);
```