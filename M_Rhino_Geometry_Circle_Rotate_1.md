# Circle.Rotate Method (Double, Vector3d, Point3d)
 

Rotates the circle through a given angle.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Rotate(
	double angle,
	Vector3d axis,
	Point3d point
)
```

**VB**<br />
``` VB
Public Function Rotate ( 
	angle As Double,
	axis As Vector3d,
	point As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>angle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Angle (in radians) of the rotation.</dd><dt>axis</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Rotation axis.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Rotation anchor point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Circle">Circle Structure</a><br /><a href="Overload_Rhino_Geometry_Circle_Rotate">Rotate Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />