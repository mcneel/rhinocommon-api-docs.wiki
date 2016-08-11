# BrepFace.TrimAwareIsoCurve Method 
 

Similar to IsoCurve function, except this function pays attention to trims on faces and may return multiple curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Curve[] TrimAwareIsoCurve(
	int direction,
	double constantParameter
)
```

**VB**<br />
``` VB
Public Function TrimAwareIsoCurve ( 
	direction As Integer,
	constantParameter As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Direction of isocurve. 
0 = Isocurve connects all points with a constant U value.

1 = Isocurve connects all points with a constant V value.</dd><dt>constantParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Surface parameter that remains identical along the isocurves.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Isoparametric curves connecting all points with the constantParameter value.

## Remarks
In this function "direction" indicates which direction the resulting curve runs. 0: horizontal, 1: vertical In the other Surface functions that take a "direction" argument, "direction" indicates if "constantParameter" is a "u" or "v" parameter.

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />