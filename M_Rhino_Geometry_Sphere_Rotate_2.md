# Sphere.Rotate Method (Double, Double, Vector3d)
 

Rotates this sphere about the center point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Rotate(
	double sinAngle,
	double cosAngle,
	Vector3d axisOfRotation
)
```

**VB**<br />
``` VB
Public Function Rotate ( 
	sinAngle As Double,
	cosAngle As Double,
	axisOfRotation As Vector3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>sinAngle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />sin(angle)</dd><dt>cosAngle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />cos(angle)</dd><dt>axisOfRotation</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />The direction of the axis of rotation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success; false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Sphere">Sphere Structure</a><br /><a href="Overload_Rhino_Geometry_Sphere_Rotate">Rotate Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />