# Arc Constructor (Point3d, Point3d, Point3d)
 

Initializes a new arc through three points. If the points are coincident or colinear, this will result in an Invalid arc.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Arc(
	Point3d startPoint,
	Point3d pointOnInterior,
	Point3d endPoint
)
```

**VB**<br />
``` VB
Public Sub New ( 
	startPoint As Point3d,
	pointOnInterior As Point3d,
	endPoint As Point3d
)
```


#### Parameters
&nbsp;<dl><dt>startPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Start point of arc.</dd><dt>pointOnInterior</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point on arc interior.</dd><dt>endPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />End point of arc.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Arc">Arc Structure</a><br /><a href="Overload_Rhino_Geometry_Arc__ctor">Arc Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />