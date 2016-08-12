# Vector3d.VectorAngle Method (Vector3d, Vector3d, Plane)
 

Computes the angle on a plane between two vectors.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double VectorAngle(
	Vector3d a,
	Vector3d b,
	Plane plane
)
```

**VB**<br />
``` VB
Public Shared Function VectorAngle ( 
	a As Vector3d,
	b As Vector3d,
	plane As Plane
) As Double
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />First vector.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Second vector.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Two-dimensional plane on which to perform the angle measurement.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />On success, the angle (in radians) between a and b as projected onto the plane; RhinoMath.UnsetValue on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3d_VectorAngle">VectorAngle Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />