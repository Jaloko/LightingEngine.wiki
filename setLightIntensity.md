### Description
The setLightIntensity function sets the internal light intensity based on the intensity value given to it. The intensity that is set with this function is then used the next time one of the createLight functions are used: [[createPointLight|createPointLight]], [[createDirectionalLight|createDirectionalLight]] or [[createSpotLight|createSpotLight]]. The minimum value the light intensity can be set to is 0. There is no cap on the highest value. A light intensity of 0 means it is the brightest a light can possibly be. The higher the value provided the less bright a light will be.
### Parameters
* intensity -  the brightness of a light

### Returns
Void
### Code example
```Javascript
var intensity = 40;

LightingEngine.setLightColour(intensity);
```