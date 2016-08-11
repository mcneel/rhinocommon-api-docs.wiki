# Curve.Trim Method (Interval)
 

Removes portions of the curve outside the specified interval.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Curve Trim(
	Interval domain
)
```

**VB**<br />
``` VB
Public Function Trim ( 
	domain As Interval
) As Curve
```


#### Parameters
&nbsp;<dl><dt>domain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Trimming interval. Portions of the curve before curve(domain[0]) and after curve(domain[1]) are removed.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />Trimmed curve if successful, null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Trim">Trim Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />