# Point2d.Add Method (Vector2d, Point2d)
 

Adds a vector with a point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point2d Add(
	Vector2d vector,
	Point2d point
)
```

**VB**<br />
``` VB
Public Shared Function Add ( 
	vector As Vector2d,
	point As Point2d
) As Point2d
```


#### Parameters
&nbsp;<dl><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2d">Rhino.Geometry.Vector2d</a><br />A vector.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />A point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point2d">Point2d</a><br />A new point that is coordinatewise summed with the vector.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point2d">Point2d Structure</a><br /><a href="Overload_Rhino_Geometry_Point2d_Add">Add Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />