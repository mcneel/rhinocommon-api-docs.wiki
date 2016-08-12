# Point3d.Add Method (Vector3d, Point3d)
 

Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point3d Add(
	Vector3d vector,
	Point3d point
)
```

**VB**<br />
``` VB
Public Shared Function Add ( 
	vector As Vector3d,
	point As Point3d
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />A new point that results from the addition of point and vector.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="Overload_Rhino_Geometry_Point3d_Add">Add Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />