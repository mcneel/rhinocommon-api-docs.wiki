# GeometryBase.Rotate Method 
 

Rotates the object about the specified axis. A positive rotation angle results in a counter-clockwise rotation about the axis (right hand rule).

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Rotate(
	double angleRadians,
	Vector3d rotationAxis,
	Point3d rotationCenter
)
```

**VB**<br />
``` VB
Public Function Rotate ( 
	angleRadians As Double,
	rotationAxis As Vector3d,
	rotationCenter As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>angleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Angle of rotation in radians.</dd><dt>rotationAxis</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Direction of the axis of rotation.</dd><dt>rotationCenter</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point on the axis of rotation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if geometry successfully rotated.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_GeometryBase">GeometryBase Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />