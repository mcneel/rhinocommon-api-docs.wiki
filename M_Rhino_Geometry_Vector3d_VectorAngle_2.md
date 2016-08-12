# Vector3d.VectorAngle Method (Vector3d, Vector3d, Vector3d)
 

Computes the angle of v1, v2 with a normal vector.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double VectorAngle(
	Vector3d v1,
	Vector3d v2,
	Vector3d vNormal
)
```

**VB**<br />
``` VB
Public Shared Function VectorAngle ( 
	v1 As Vector3d,
	v2 As Vector3d,
	vNormal As Vector3d
) As Double
```


#### Parameters
&nbsp;<dl><dt>v1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />First vector.</dd><dt>v2</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Second vector.</dd><dt>vNormal</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Normal vector.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />On success, the angle (in radians) between a and b with respect of normal vector; RhinoMath.UnsetValue on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3d_VectorAngle">VectorAngle Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />