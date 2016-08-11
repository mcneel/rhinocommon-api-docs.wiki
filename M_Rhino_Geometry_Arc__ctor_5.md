# Arc Constructor (Point3d, Vector3d, Point3d)
 

Initializes a new arc from end points and a tangent vector. If the tangent is parallel with the endpoints this will result in an Invalid arc.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Arc(
	Point3d pointA,
	Vector3d tangentA,
	Point3d pointB
)
```

**VB**<br />
``` VB
Public Sub New ( 
	pointA As Point3d,
	tangentA As Vector3d,
	pointB As Point3d
)
```


#### Parameters
&nbsp;<dl><dt>pointA</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Start point of arc.</dd><dt>tangentA</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Tangent at start of arc.</dd><dt>pointB</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />End point of arc.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Arc">Arc Structure</a><br /><a href="Overload_Rhino_Geometry_Arc__ctor">Arc Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />