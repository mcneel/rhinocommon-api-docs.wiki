# Curve.NormalizedLengthParameters Method (Double[], Double, Double, Interval)
 

Input the parameter of the point on the curve that is a prescribed arc length from the start of the curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double[] NormalizedLengthParameters(
	double[] s,
	double absoluteTolerance,
	double fractionalTolerance,
	Interval subdomain
)
```

**VB**<br />
``` VB
Public Function NormalizedLengthParameters ( 
	s As Double(),
	absoluteTolerance As Double,
	fractionalTolerance As Double,
	subdomain As Interval
) As Double()
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />Array of normalized arc length parameters. E.g., 0 = start of curve, 1/2 = midpoint of curve, 1 = end of curve.</dd><dt>absoluteTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If absoluteTolerance > 0, then the difference between (s[i+1]-s[i])*curve_length and the length of the curve segment from t[i] to t[i+1] will be <= absoluteTolerance.</dd><dt>fractionalTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Desired fractional precision for each segment. fabs("true" length - actual length)/(actual length) <= fractionalTolerance.</dd><dt>subdomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The calculation is performed on the specified sub-domain of the curve. A 0.0 s value corresponds to subdomain->Min() and a 1.0 s value corresponds to subdomain->Max().</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>[]<br />If successful, array of curve parameters such that the length of the curve from its start to t[i] is s[i]*curve_length. Null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_NormalizedLengthParameters">NormalizedLengthParameters Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />