# Curve.GetLength Method (Double)
 

Get the length of the curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double GetLength(
	double fractionalTolerance
)
```

**VB**<br />
``` VB
Public Function GetLength ( 
	fractionalTolerance As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>fractionalTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Desired fractional precision. fabs(("exact" length from start to t) - arc_length)/arc_length <= fractionalTolerance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The length of the curve on success, or zero on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_GetLength">GetLength Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />