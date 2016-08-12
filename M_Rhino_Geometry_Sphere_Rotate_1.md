# Sphere.Rotate Method (Double, Vector3d, Point3d)
 

Rotates this sphere about a point and an axis.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Rotate(
	double angleRadians,
	Vector3d axisOfRotation,
	Point3d centerOfRotation
)
```

**VB**<br />
``` VB
Public Function Rotate ( 
	angleRadians As Double,
	axisOfRotation As Vector3d,
	centerOfRotation As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>angleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Rotation angle (in Radians)</dd><dt>axisOfRotation</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Axis of rotation.</dd><dt>centerOfRotation</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Center of rotation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success; false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Sphere">Sphere Structure</a><br /><a href="Overload_Rhino_Geometry_Sphere_Rotate">Rotate Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />