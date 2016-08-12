# Plane Constructor (Point3d, Vector3d, Vector3d)
 

Constructs a plane from a point and two vectors in the plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Plane(
	Point3d origin,
	Vector3d xDirection,
	Vector3d yDirection
)
```

**VB**<br />
``` VB
Public Sub New ( 
	origin As Point3d,
	xDirection As Vector3d,
	yDirection As Vector3d
)
```


#### Parameters
&nbsp;<dl><dt>origin</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Origin point of the plane.</dd><dt>xDirection</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Non-zero vector in the plane that determines the x-axis direction.</dd><dt>yDirection</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Non-zero vector not parallel to x_dir that is used to determine the yaxis direction. y_dir does not need to be perpendicular to x_dir.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Plane">Plane Structure</a><br /><a href="Overload_Rhino_Geometry_Plane__ctor">Plane Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />