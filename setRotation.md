### Description
The setRotation function sets the rotation of a [[polygon|Polygon]] or [[light|Light]] based on the angle value given to it. This will draw the object based on the rotation next [[render|render]] function call. This function is only accessible through a [[polygon|Polygon]] or [[light|Light]] object which can be obtained using these functions: [[getForeground|getForeground]], [[getBackground|getBackground]] or [[getLight|getLight]].
### Parameters
* angle - angle to be set

### Returns
Void
### Code example
An example of setting a polygons rotation using the function.
```Javascript
var index = 0;
var angle = 90;
var polygon = LightingEngine.getForeground(index);

polygon.setRotation(angle);
```