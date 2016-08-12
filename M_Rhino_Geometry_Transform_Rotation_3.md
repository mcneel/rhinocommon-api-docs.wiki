# Transform.Rotation Method (Double, Vector3d, Point3d)
 

Constructs a new rotation transformation with specified angle, rotation center and rotation axis.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform Rotation(
	double angleRadians,
	Vector3d rotationAxis,
	Point3d rotationCenter
)
```

**VB**<br />
``` VB
Public Shared Function Rotation ( 
	angleRadians As Double,
	rotationAxis As Vector3d,
	rotationCenter As Point3d
) As Transform
```


#### Parameters
&nbsp;<dl><dt>angleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Angle (in Radians) of the rotation.</dd><dt>rotationAxis</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Axis direction of rotation operation.</dd><dt>rotationCenter</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Center point of rotation. Rotation axis is vertical.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which rotates geometry around an anchor point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_Rotation">Rotation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />