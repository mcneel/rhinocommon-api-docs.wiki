# Point3d.Subtract Method (Point3d, Vector3d)
 

Subtracts a vector from a point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point3d Subtract(
	Point3d point,
	Vector3d vector
)
```

**VB**<br />
``` VB
Public Shared Function Subtract ( 
	point As Point3d,
	vector As Vector3d
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point.</dd><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />A new point that is the difference of point minus vector.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="Overload_Rhino_Geometry_Point3d_Subtract">Subtract Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />