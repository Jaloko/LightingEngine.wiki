### Description
The setRadius function sets the radius of a [[light|Light]] based on the radius value given to it. This will draw the light based on the radius next [[render|render]] function call. This function is only accessible through a [[light|Light]] object which can be obtained using the [[getLight|getLight]] function. This function will only affect a spot light which can be created with the [[createSpotLight|createSpotLight]] function.
### Parameters
* radius - radius to be set

### Returns
Void
### Code example
An example of setting a lights radius using the function.
```Javascript
var index = 0;
var radius = 250;
var light = LightingEngine.getLight(index);

light.setRadius(radius);
```