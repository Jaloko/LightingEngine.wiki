### Description
The setExtendedLightMode function sets the extended light mode based on the parameter value given to it. By default the extended light mode is set to false. If this feature is set to true when a light is on top of a foreground object, shadows will not be cast off that object. When set to false shadows will be cast off the foreground object which causes a shadow around that object.
### Parameters
* lightMode - boolean, true means on

### Returns
Void
### Code example
```Javascript
var index = 0;
var lightMode = true;
var light = LightingEngine.getLight(index);

light.setExtendedLightMode(lightMode);
```