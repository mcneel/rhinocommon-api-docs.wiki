# Curve.TryGetPlane Method (Plane, Double)
 

Test a curve for planarity and return the plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetPlane(
	out Plane plane,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function TryGetPlane ( 
	<OutAttribute> ByRef plane As Plane,
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />On success, the plane parameters are filled in.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use when checking.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if there is a plane such that the maximum distance from the curve to the plane is <= tolerance.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_TryGetPlane">TryGetPlane Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />