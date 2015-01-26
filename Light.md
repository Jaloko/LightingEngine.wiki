### Description
The Light class holds the values that decide how and where a light is rendered on the canvas. This is based on the parameter values given to it when created with any of the following functions: [[createPointLight|createPointLight]], [[createDirectionalLight|createDirectionalLight]] or [[createSpotLight|createSpotLight]]. Lights cast shadows off [[polygons|Polygon]] if they are in the foreground layer. This class also has functions which let you change the position, rotation or radius. When setting the position, rotation or radius of a light it is recommended to use the provided functions and not the variables. This however unlike the [[polygon|Polygon]] is not necessary as no errors will be caused.
### Variables
* location - object of x and y positions of the light
* rotation - rotation of the light (only for directional light)
* radius - the radius of the light (only for spot light)
* type - a string identifying what type of light it is
* red - the amount of red in the light
* green - the amount of green in the light
* blue - the amount of blue in the light
* intensity - how bright the light is

### Functions
* [[setPosition|setPosition]]
* [[setRotation|setRotation]]
* [[setRadius|setRadius]]

### Code example
Setting the position and rotation of a directional light and setting the radius of a spot light.
```Javascript
// Directional Light
var index = 0;
var directionalLight = LightingEngine.getLight(index);
var x = 100, y = 100;
var angle = 90;

directionalLight.setPosition(x, y);
directionalLight.setRotation(angle);

// Spot light
index = 1;
var spotLight = LightingEngine.getLight(index);
var radius = 250;

spotLight.setRadius(radius);
```