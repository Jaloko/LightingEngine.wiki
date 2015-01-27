### Description
The setForegroundBlending function allows lights to blend with foreground objects based on the blend value given to it. If this function is set to true lights will be rendered a second time on top of all foreground objects at a third of the brightness. This gives the appearance that the lights are affecting the foreground objects.
### Parameters
* blend - is foreground blending on (true/false)

### Returns
Void
### Code example
```Javascript
var blend = true;

LightingEngine.setForegroundBlending(blend);
```