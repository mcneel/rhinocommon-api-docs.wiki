# Curve.GetLength Method (Interval)
 

Get the length of a sub-section of the curve with a fractional tolerance of 1e-8.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double GetLength(
	Interval subdomain
)
```

**VB**<br />
``` VB
Public Function GetLength ( 
	subdomain As Interval
) As Double
```


#### Parameters
&nbsp;<dl><dt>subdomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The calculation is performed on the specified sub-domain of the curve (must be non-decreasing).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The length of the sub-curve on success, or zero on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_GetLength">GetLength Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />