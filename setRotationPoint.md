### Description
The setRotationPoint function sets the rotation point of a [[polygon|Polygon]] based on the parameter values given to it. This will draw the object based on the rotation around the rotation point next [[render|render]] function call. This function is only accessible through a [[polygon|Polygon]] object which can be obtained using these functions: [[getForeground|getForeground]] or [[getBackground|getBackground]].
### Parameters
* x - x of rotation point to be set
* y - y of rotation point to be set

### Returns
Void
### Code example
An example of setting a polygons rotation point using the function.
```Javascript
var index = 0;
var x = 100, y = 100;
var polygon = LightingEngine.getForeground(index);

polygon.setRotationPoint(x, y);
```