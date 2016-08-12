# BezierCurve.CreateCubicBeziers Method 
 

Constructs an array of cubic, non-rational beziers that fit a curve to a tolerance.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static BezierCurve[] CreateCubicBeziers(
	Curve sourceCurve,
	double distanceTolerance,
	double kinkTolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateCubicBeziers ( 
	sourceCurve As Curve,
	distanceTolerance As Double,
	kinkTolerance As Double
) As BezierCurve()
```


#### Parameters
&nbsp;<dl><dt>sourceCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />A curve to approximate.</dd><dt>distanceTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The max fitting error. Use RhinoMath.SqrtEpsilon as a minimum.</dd><dt>kinkTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If the input curve has a g1-discontinuity with angle radian measure greater than kinkTolerance at some point P, the list of beziers will also have a kink at P.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BezierCurve">BezierCurve</a>[]<br />A new array of bezier curves. The array can be empty and might contain null items.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BezierCurve">BezierCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />