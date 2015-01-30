### Description
The checkPointCollision function checks if a point is colliding with any of the foreground or background object based on the parameter values given to it. This function returns true or false. True means the point is intersecting with the object.
### Parameters
* testX - x position of the point to check
* testY - y position of the point to check
* object - foreground or background object to check against

### Returns
Boolean
### Code example
```Javascript
var testX = 100, testY = 100;
var index = 0;
var object = LightingEngine.getForeground(index);

LightingEngine.checkCollisionPoint(testX, testY, object);
```