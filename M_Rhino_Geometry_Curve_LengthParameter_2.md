# Curve.LengthParameter Method (Double, Double, Double)
 

Gets the parameter along the curve which coincides with a given length along the curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool LengthParameter(
	double segmentLength,
	out double t,
	double fractionalTolerance
)
```

**VB**<br />
``` VB
Public Function LengthParameter ( 
	segmentLength As Double,
	<OutAttribute> ByRef t As Double,
	fractionalTolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>segmentLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Length of segment to measure. Must be less than or equal to the length of the curve.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter such that the length of the curve from the curve start point to t equals s.</dd><dt>fractionalTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Desired fractional precision. fabs(("exact" length from start to t) - arc_length)/arc_length <= fractionalTolerance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_LengthParameter">LengthParameter Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />