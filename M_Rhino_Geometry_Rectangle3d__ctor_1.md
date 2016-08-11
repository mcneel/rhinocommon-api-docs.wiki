# Rectangle3d Constructor (Plane, Point3d, Point3d)
 

Initializes a new rectangle from a base plane and two corner points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Rectangle3d(
	Plane plane,
	Point3d cornerA,
	Point3d cornerB
)
```

**VB**<br />
``` VB
Public Sub New ( 
	plane As Plane,
	cornerA As Point3d,
	cornerB As Point3d
)
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Base plane for Rectangle.</dd><dt>cornerA</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />First corner of Rectangle (will be projected onto plane).</dd><dt>cornerB</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Second corner of Rectangle (will be projected onto plane).</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Rectangle3d">Rectangle3d Structure</a><br /><a href="Overload_Rhino_Geometry_Rectangle3d__ctor">Rectangle3d Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />