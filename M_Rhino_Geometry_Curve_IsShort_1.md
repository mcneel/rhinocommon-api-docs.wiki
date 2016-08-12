# Curve.IsShort Method (Double, Interval)
 

Used to quickly find short curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsShort(
	double tolerance,
	Interval subdomain
)
```

**VB**<br />
``` VB
Public Function IsShort ( 
	tolerance As Double,
	subdomain As Interval
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Length threshold value for "shortness".</dd><dt>subdomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The test is performed on the interval that is the intersection of subdomain with Domain()</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the length of the curve is <= tolerance.

## Remarks
Faster than calling Length() and testing the result.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_IsShort">IsShort Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />