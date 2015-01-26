### Description
The setAmbientLight function sets the internal ambient light colour based on the parameter values given to it. The colour that is set with this function is multiplied against all [[polygon|Polygon]] colours and textures when they are rendered. This allows you to globally make polygons darker or brighter. The ambient light does not affect the light colours.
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

LightingEngine.setAmbientLight(r, g, b, a);
```