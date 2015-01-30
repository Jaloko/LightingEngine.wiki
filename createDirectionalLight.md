### Description
The createDirectionalLight function creates a directional light based on the parameter values given to it. A directional light is where light is emitted in a limited space on an angle. Lights use internal colour and intensity variables in the engine to change the colour or how bright a [[light|Light]] is on creation. To set the [[light|Light]] colour of a light the [[setLightColour|setLightColour]] function must be called before the createDirectionalLight function is called. To set the [[light|Light]] intensity of a directional light the [[setLightIntensity|setLightIntensity]] function must be called before the createDirectionalLight function is called. The x and y parameters are based on where the light is emitting from. The angle parameter is in degrees. The angleRange parameter takes an angle between 0 and 179.
### Parameters
* x - x position of the light
* y - y position of the light
* angle - angle of the light in degrees
* angleRange - range that the light can emit in (degrees)

### Returns
Void
### Code example
```Javascript
var x = 100, y = 100;
var angle = 90;
var angleRange = 90;

LightingEngine.createDirectionalLight(x, y, angle, angleRange);
```