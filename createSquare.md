### Description
The createSquare function creates a textured square based on the parameter values given to it. This function is similar to the [[createCustomPolygon|createCustomPolygon]] function.
### Parameters
* x - x position of the square
* y - y position of the square
* faceSize - size each face will be
* textureURL - the url to the image being textured to the square
* isForeground - the layer the square will be drawn on (true/false)

### Returns
Void
### Code example
```Javascript
var x = 100, y = 100;
var faceSize = 50;
var textureURL = "images/example.png";
var isForeground = true;

LightingEngine.createSquare(x, y, faceSize, textureURL, isForeground);
```