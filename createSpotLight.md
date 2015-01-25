### Description
The createSpotlLight function creates a spot light based on the parameter values given to it. A spot light in the engine works the same a point light but has a limited radius. This makes it much more efficient when it comes to casting shadows. Lights use internal colour and intensity variables in the engine to change the colour or how bright a [[light|Light]] is on creation. To set the [[light|Light]] colour of a light the [[setLightColour|setLightColour]] function must be called before the createSpotLight function is called. To set the [[light|Light]] intensity of a point light the [[setLightIntensity|setLightIntensity]] function must be called before the createSpotLight function is called. The x and y parameters are based on the center position of the [[light|Light]].
### Parameters
* x - x position of the light
* y - y position of the light
* radius - radius the light can emit to

### Returns
Void
### Code example
```Javascript
var x = 100, y = 100;
var radius = 200;

LightingEngine.createSpotLight(x, y, radius);
```