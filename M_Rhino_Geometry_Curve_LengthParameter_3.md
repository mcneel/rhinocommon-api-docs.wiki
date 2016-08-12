# Curve.LengthParameter Method (Double, Double, Double, Interval)
 

Gets the parameter along the curve which coincides with a given length along the curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool LengthParameter(
	double segmentLength,
	out double t,
	double fractionalTolerance,
	Interval subdomain
)
```

**VB**<br />
``` VB
Public Function LengthParameter ( 
	segmentLength As Double,
	<OutAttribute> ByRef t As Double,
	fractionalTolerance As Double,
	subdomain As Interval
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>segmentLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Length of segment to measure. Must be less than or equal to the length of the subdomain.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter such that the length of the curve from the start of the subdomain to t is s.</dd><dt>fractionalTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Desired fractional precision. fabs(("exact" length from start to t) - arc_length)/arc_length <= fractionalTolerance.</dd><dt>subdomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The calculation is performed on the specified sub-domain of the curve rather than the whole curve.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_LengthParameter">LengthParameter Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />