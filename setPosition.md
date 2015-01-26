### Description
The setPosition function sets the position of a [[polygon|Polygon]] or [[light|Light]] based on the parameter values given to it.  This will draw the object based on the position next [[render|render]] function call. This function is only accessible through a polygon or light object which can be obtained using these functions: [[getForeground|getForeground]], [[getBackground|getBackground]] or [[getLight|getLight]].
### Parameters
* x -  x position to be set
* y -  y position to be set

### Returns
Void
### Code example
An example of setting a polygons position using the function.
```Javascript
var index = 0;
var x = 100, y = 100;
var polygon = LightingEngine.getForeground(index);

polygon.setPosition(x, y);
```