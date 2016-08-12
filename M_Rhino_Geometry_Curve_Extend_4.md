# Curve.Extend Method (Double, Double)
 

Where possible, analytically extends curve to include the given domain. This will not work on closed curves. The original curve will be identical to the restriction of the resulting curve to the original curve domain.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve Extend(
	double t0,
	double t1
)
```

**VB**<br />
``` VB
Public Function Extend ( 
	t0 As Double,
	t1 As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Start of extension domain, if the start is not inside the Domain of this curve, an attempt will be made to extend the curve.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />End of extension domain, if the end is not inside the Domain of this curve, an attempt will be made to extend the curve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />Extended curve on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Extend">Extend Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />