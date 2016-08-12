# Curve.Fair Method 
 

Fairs a curve object. Fair works best on degree 3 (cubic) curves. Attempts to remove large curvature variations while limiting the geometry changes to be no more than the specified tolerance.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve Fair(
	double distanceTolerance,
	double angleTolerance,
	int clampStart,
	int clampEnd,
	int iterations
)
```

**VB**<br />
``` VB
Public Function Fair ( 
	distanceTolerance As Double,
	angleTolerance As Double,
	clampStart As Integer,
	clampEnd As Integer,
	iterations As Integer
) As Curve
```


#### Parameters
&nbsp;<dl><dt>distanceTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Maximum allowed distance the faired curve is allowed to deviate from the input.</dd><dt>angleTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />(in radians) kinks with angles <= angleTolerance are smoothed out 0.05 is a good default.</dd><dt>clampStart</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of (control vertices-1) to preserve at start. 
0 = preserve start point

1 = preserve start point and 1st derivative

2 = preserve start point, 1st and 2nd derivative</dd><dt>clampEnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Same as clampStart.</dd><dt>iterations</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of iteratoins to use in adjusting the curve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />Returns new faired Curve on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />