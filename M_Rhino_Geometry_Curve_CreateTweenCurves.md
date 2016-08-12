# Curve.CreateTweenCurves Method (Curve, Curve, Int32)
 

**Note: This API is now obsolete.**

Creates curves between two open or closed input curves. Uses the control points of the curves for finding tween curves. That means the first control point of first curve is matched to first control point of the second curve and so on. There is no matching of curves direction. Caller must match input curves direction before calling the function.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use version that takes tolerance as input")]
public static Curve[] CreateTweenCurves(
	Curve curve0,
	Curve curve1,
	int numCurves
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use version that takes tolerance as input")>
Public Shared Function CreateTweenCurves ( 
	curve0 As Curve,
	curve1 As Curve,
	numCurves As Integer
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curve0</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The first, or starting, curve.</dd><dt>curve1</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The second, or ending, curve.</dd><dt>numCurves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of tween curves to create.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of joint curves. This array can be empty.

## Version Information


####  
Supported in: 5D58w<br />Obsolete (compiler warning) in 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateTweenCurves">CreateTweenCurves Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />