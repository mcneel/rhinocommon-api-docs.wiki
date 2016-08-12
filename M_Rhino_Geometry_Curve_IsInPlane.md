# Curve.IsInPlane Method (Plane)
 

Test a curve to see if it lies in a specific plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsInPlane(
	Plane testPlane
)
```

**VB**<br />
``` VB
Public Function IsInPlane ( 
	testPlane As Plane
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>testPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane to test for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the maximum distance from the curve to the testPlane is <= RhinoMath.ZeroTolerance.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_IsInPlane">IsInPlane Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />