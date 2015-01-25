### Description
The getLight function gets a [[light|Light]] based on the index given to it. Lights can be created with the following functions: [[createPointLight|createPointLight]], [[createDirectionalLight|createDirectionalLight]] and [[createSpotLight|createSpotLight]].
### Parameters
* index - index of the light

### Returns
[[Light|Light]]
### Code example
```Javascript
var index = 0;

LightingEngine.getLight(index);
```