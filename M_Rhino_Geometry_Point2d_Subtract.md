# Point2d.Subtract Method (Point2d, Point2d)
 

Subtracts the second point from the first point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector2d Subtract(
	Point2d point1,
	Point2d point2
)
```

**VB**<br />
``` VB
Public Shared Function Subtract ( 
	point1 As Point2d,
	point2 As Point2d
) As Vector2d
```


#### Parameters
&nbsp;<dl><dt>point1</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />A point (minuend).</dd><dt>point2</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />A point (subtrahend).</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector2d">Vector2d</a><br />A new vector that is point1 coordinatewise subtracted by point2.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point2d">Point2d Structure</a><br /><a href="Overload_Rhino_Geometry_Point2d_Subtract">Subtract Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />