### Description
The createPolygon function creates a [[polygon|Polygon]] based on the parameter values given to it. Polygons created with this function will always have equal face sizes based on the 'faceSize' parameter. Currently the x and y positions of polygons are actually in the center of the [[polygon|Polygon]]. Once a [[polygon|Polygon]] has been created the next time the [[render|render]] function is called it will be drawn.
### Parameters
* x - x position of the polygon
* y - y position of the polygon
* numberOfVertices - number of faces the polygon will have
* faceSize - size each face will be
* colour - colour the entire polygon will be
* isForeground - the layer the polygon will be drawn on (true/false)

### Returns
Void
### Code example
```Javascript
var x = 100, y = 100;
var numberOfVertices = 10; 
var faceSize = 50;
var colour = { r: 255, g: 255, b: 255, a: 255 };
var isForeground = true;

LightingEngine.createPolygon(x, y, numberOfVertices, faceSize, colour, isForeground);
```