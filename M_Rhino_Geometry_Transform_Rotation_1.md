# Transform.Rotation Method (Vector3d, Vector3d, Vector3d, Vector3d, Vector3d, Vector3d)
 

Constructs a transformation that maps X0 to X1, Y0 to Y1, Z0 to Z1.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform Rotation(
	Vector3d x0,
	Vector3d y0,
	Vector3d z0,
	Vector3d x1,
	Vector3d y1,
	Vector3d z1
)
```

**VB**<br />
``` VB
Public Shared Function Rotation ( 
	x0 As Vector3d,
	y0 As Vector3d,
	z0 As Vector3d,
	x1 As Vector3d,
	y1 As Vector3d,
	z1 As Vector3d
) As Transform
```


#### Parameters
&nbsp;<dl><dt>x0</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />First "from" vector.</dd><dt>y0</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Second "from" vector.</dd><dt>z0</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Third "from" vector.</dd><dt>x1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />First "to" vector.</dd><dt>y1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Second "to" vector.</dd><dt>z1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Third "to" vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A rotation transformation value.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_Rotation">Rotation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />