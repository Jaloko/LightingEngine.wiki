### Description
The Polygon class holds the values that decide how and where a polygon is rendered on the canvas. This is based on the parameter values given to it when created with any of the following functions: [[createPolygon|createPolygon]], [[createCustomPolygon|createCustomPolygon]] or [[createSquare|createSquare]]. This class also has functions which let you change the position or rotation. When setting the position, rotation or rotation point of a polygon you should only use the provided functions and not the variables. This is because the polygon needs to be flagged so that things like the shadow vertices can be recalculated. Do not try and change the variables as it will most likely not work correctly or cause an error.
### Variables
* x - x position of the polygon
* y - y position of the polygon
* rotation - rotation of the polygon
* rotationPoint - the point the polygon will rotate around
* faceSize - face size of the polygon
* colour - the polygons colour (if it has one)
* textureURL - the polygons texture url (if it has one)

### Functions
* [[setPosition|setPosition]]
* [[setRotation|setRotation]]
* [[setRotationPoint|setRotationPoint]]

### Code example
Setting a polygons position, rotation point and rotation.
```Javascript
var index = 0;
var polygon = LightingEngine.getForeground(index);
var x = 100, y = 100;
var angle = 90;

polygon.setPosition(x, y);
// Set to center of polygon so it rotates on the spot
polygon.setRotationPoint(x + polygon.faceSize / 2, y + polygon.faceSize / 2);
polygon.setRotation(angle);
```