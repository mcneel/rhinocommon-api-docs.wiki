# Transform.Shear Method 
 

Constructs a Shear transformation.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform Shear(
	Plane plane,
	Vector3d x,
	Vector3d y,
	Vector3d z
)
```

**VB**<br />
``` VB
Public Shared Function Shear ( 
	plane As Plane,
	x As Vector3d,
	y As Vector3d,
	z As Vector3d
) As Transform
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Base plane for shear.</dd><dt>x</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Shearing vector along plane x-axis.</dd><dt>y</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Shearing vector along plane y-axis.</dd><dt>z</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Shearing vector along plane z-axis.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which shear geometry.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />