# Circle.Rotate Method (Double, Double, Vector3d)
 

Rotates the circle around an axis that starts at the base plane origin.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Rotate(
	double sinAngle,
	double cosAngle,
	Vector3d axis
)
```

**VB**<br />
``` VB
Public Function Rotate ( 
	sinAngle As Double,
	cosAngle As Double,
	axis As Vector3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>sinAngle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The value returned by Math.Sin(angle) to compose the rotation.</dd><dt>cosAngle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The value returned by Math.Cos(angle) to compose the rotation.</dd><dt>axis</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A rotation axis.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Circle">Circle Structure</a><br /><a href="Overload_Rhino_Geometry_Circle_Rotate">Rotate Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />