# Transform.Mirror Method (Point3d, Vector3d)
 

Create mirror transformation matrix The mirror transform maps a point Q to Q - (2*(Q-P)oN)*N, where P = pointOnMirrorPlane and N = normalToMirrorPlane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform Mirror(
	Point3d pointOnMirrorPlane,
	Vector3d normalToMirrorPlane
)
```

**VB**<br />
``` VB
Public Shared Function Mirror ( 
	pointOnMirrorPlane As Point3d,
	normalToMirrorPlane As Vector3d
) As Transform
```


#### Parameters
&nbsp;<dl><dt>pointOnMirrorPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point on the mirror plane.</dd><dt>normalToMirrorPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Normal vector to the mirror plane.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which mirrors geometry in a specified plane.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_Mirror">Mirror Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />