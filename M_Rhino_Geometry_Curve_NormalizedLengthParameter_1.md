# Curve.NormalizedLengthParameter Method (Double, Double, Interval)
 

Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve. A fractional tolerance of 1e-8 is used in this version of the function.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool NormalizedLengthParameter(
	double s,
	out double t,
	Interval subdomain
)
```

**VB**<br />
``` VB
Public Function NormalizedLengthParameter ( 
	s As Double,
	<OutAttribute> ByRef t As Double,
	subdomain As Interval
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Normalized arc length parameter. E.g., 0 = start of curve, 1/2 = midpoint of curve, 1 = end of curve.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter such that the length of the curve from its start to t is arc_length.</dd><dt>subdomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The calculation is performed on the specified sub-domain of the curve.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_NormalizedLengthParameter">NormalizedLengthParameter Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />