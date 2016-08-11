# Curve.Split Method (IEnumerable(Double))
 

Splits (divides) the curve at a series of specified parameters. The parameter must be in the interior of the curve's domain.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Curve[] Split(
	IEnumerable<double> t
)
```

**VB**<br />
``` VB
Public Function Split ( 
	t As IEnumerable(Of Double)
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />Parameters to split the curve at in the interval returned by Domain().</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Multiple curves on success, null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Split">Split Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />