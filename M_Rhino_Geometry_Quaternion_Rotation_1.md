# Quaternion.Rotation Method (Double, Vector3d)
 

Returns the unit quaternion cos(angle/2), sin(angle/2)*x, sin(angle/2)*y, sin(angle/2)*z where (x,y,z) is the unit vector parallel to axis. This is the unit quaternion that represents the rotation of angle about axis.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Quaternion Rotation(
	double angle,
	Vector3d axisOfRotation
)
```

**VB**<br />
``` VB
Public Shared Function Rotation ( 
	angle As Double,
	axisOfRotation As Vector3d
) As Quaternion
```


#### Parameters
&nbsp;<dl><dt>angle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />An angle in radians.</dd><dt>axisOfRotation</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />The axis of rotation.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Quaternion">Quaternion</a><br />A new quaternion.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="Overload_Rhino_Geometry_Quaternion_Rotation">Rotation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />