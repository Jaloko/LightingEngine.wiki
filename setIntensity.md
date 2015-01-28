### Description
The setIntensity function sets the light intensity based on the parameter values given to it. The minimum value the light intensity can be set to is 0. There is no cap on the highest value. A light intensity of 0 means it is the brightest a light can possibly be. The higher the value provided the less bright a light will be.
### Parameters
* intensity - the brightness of a light

### Returns
Void
### Code example
```Javascript
var index = 0;
var intensity = 40;
var light = LightingEngine.getLight(index);

light.setIntensity(intensity);
```