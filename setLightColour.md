### Description
The setLightColour function sets the internal light colour based on the parameter values given to it. The colour that is set with this function is then used the next time one of the createLight functions are used: [[createPointLight|createPointLight]], [[createDirectionalLight|createDirectionalLight]] or [[createSpotLight|createSpotLight]]. The values for each parameter should range from 0 to 255.
### Parameters
* r - amount of red in the colour
* g - amount of green in the colour
* b - amount of blue in the colour

### Returns
Void
### Code example
```Javascript
var r = 255;
var g = 255;
var b = 255;

LightingEngine.setLightColour(r, g, b);
```