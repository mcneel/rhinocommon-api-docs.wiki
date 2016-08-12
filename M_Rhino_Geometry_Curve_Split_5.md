# Curve.Split Method (Double)
 

Splits (divides) the curve at the specified parameter. The parameter must be in the interior of the curve's domain.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve[] Split(
	double t
)
```

**VB**<br />
``` VB
Public Function Split ( 
	t As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter to split the curve at in the interval returned by Domain().</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Two curves on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Split">Split Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />