# Surface.CreateExtrusionToPoint Method 
 

Constructs a surface by extruding a curve to a point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Surface CreateExtrusionToPoint(
	Curve profile,
	Point3d apexPoint
)
```

**VB**<br />
``` VB
Public Shared Function CreateExtrusionToPoint ( 
	profile As Curve,
	apexPoint As Point3d
) As Surface
```


#### Parameters
&nbsp;<dl><dt>profile</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Profile curve to extrude.</dd><dt>apexPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Apex point of extrusion.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />A Surface on success or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />