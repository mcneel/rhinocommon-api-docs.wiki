# Curve.CreateTweenCurvesWithMatching Method 
 

Creates curves between two open or closed input curves. Make the structure of input curves compatible if needed. Refits the input curves to have the same structure. The resulting curves are usually more complex than input unless input curves are compatible and no refit is needed. There is no matching of curves direction. Caller must match input curves direction before calling the function.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Curve[] CreateTweenCurvesWithMatching(
	Curve curve0,
	Curve curve1,
	int numCurves
)
```

**VB**<br />
``` VB
Public Shared Function CreateTweenCurvesWithMatching ( 
	curve0 As Curve,
	curve1 As Curve,
	numCurves As Integer
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curve0</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The first, or starting, curve.</dd><dt>curve1</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The second, or ending, curve.</dd><dt>numCurves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of tween curves to create.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of joint curves. This array can be empty.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />