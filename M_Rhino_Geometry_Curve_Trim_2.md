# Curve.Trim Method (Double, Double)
 

Removes portions of the curve outside the specified interval.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve Trim(
	double t0,
	double t1
)
```

**VB**<br />
``` VB
Public Function Trim ( 
	t0 As Double,
	t1 As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Start of the trimming interval. Portions of the curve before curve(t0) are removed.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />End of the trimming interval. Portions of the curve after curve(t1) are removed.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />Trimmed portion of this curve is successfull, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Trim">Trim Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />