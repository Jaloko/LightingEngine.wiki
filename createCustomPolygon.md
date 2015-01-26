### Description
The createCustomPolygon function creates a [[polygon|Polygon]] based on the parameter values given to it. The difference between this function and the [[createPolygon|createPolygon]] function is that this function is for drawing textures that may not be a square. A parameter of this function is vertices, this means if the [[polygon|Polygon]] is in the foreground you can create custom polygonal shadows. This function is similar to the [[createSquare|createSquare]] function.
### Parameters
* x - x position of the polygon
* y - y position of the polygon
* faceSize - size each face will be
* vertices - an array of x and y coordinates to make up a polygon
* textureURL - the url to the image being textured to the polygon
* isForeground - the layer the polygon will be drawn on (true/false)

### Returns
Void
### Code example
```Javascript
var x = 100, y = 100;
var faceSize = 50;
var vertices = [
    {x: 20, y: 0},
    {x: 20, y: 50},
    {x: 30, y: 50},
    {x: 30, y: 0}
];
var textureURL = "images/example.png";
var isForeground = true;

LightingEngine.createCustomPolygon(x, y, faceSize, vertices, textureURL, isForeground);
```