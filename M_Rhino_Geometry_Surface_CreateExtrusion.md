# Surface.CreateExtrusion Method 
 

Constructs a surface by extruding a curve along a vector.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Surface CreateExtrusion(
	Curve profile,
	Vector3d direction
)
```

**VB**<br />
``` VB
Public Shared Function CreateExtrusion ( 
	profile As Curve,
	direction As Vector3d
) As Surface
```


#### Parameters
&nbsp;<dl><dt>profile</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Profile curve to extrude.</dd><dt>direction</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Direction and length of extrusion.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />A surface on success or null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />