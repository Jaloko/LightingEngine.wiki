### Description
The createPointLight function creates a point light based on the parameter values given to it. A point light is where light is emitted in all directions from a single point. Lights use internal colour and intensity variables in the engine to change the colour or how bright a [[light|Light]] is on creation. To set the [[light|Light]] colour of a light the [[setLightColour|setLightColour]] function must be called before the createPointLight function is called. To set the [[light|Light]] intensity of a point light the [[setLightIntensity|setLightIntensity]] function must be called before the createPointLight function is called. The x and y parameters are based on the center position of the [[light|Light]].
### Parameters
* x - x position of the light
* y - y position of the light

### Returns
Void
### Code example
```Javascript
var x = 100, y = 100;

LightingEngine.createPointLight(x, y);
```