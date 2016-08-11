# Curve.CreateBooleanDifference Method (Curve, Curve)
 

Calculates the boolean difference between two closed, planar curves. Note, curves must be co-planar.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Curve[] CreateBooleanDifference(
	Curve curveA,
	Curve curveB
)
```

**VB**<br />
``` VB
Public Shared Function CreateBooleanDifference ( 
	curveA As Curve,
	curveB As Curve
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The first closed, planar curve.</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The second closed, planar curve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Result curves on success, empty array if no difference could be calculated.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateBooleanDifference">CreateBooleanDifference Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />