# Transform.Rotation Method (Vector3d, Vector3d, Point3d)
 

Constructs a new rotation transformation with start and end directions and rotation center.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform Rotation(
	Vector3d startDirection,
	Vector3d endDirection,
	Point3d rotationCenter
)
```

**VB**<br />
``` VB
Public Shared Function Rotation ( 
	startDirection As Vector3d,
	endDirection As Vector3d,
	rotationCenter As Point3d
) As Transform
```


#### Parameters
&nbsp;<dl><dt>startDirection</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A start direction.</dd><dt>endDirection</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />An end direction.</dd><dt>rotationCenter</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A rotation center.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which rotates geometry around an anchor point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_Rotation">Rotation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />