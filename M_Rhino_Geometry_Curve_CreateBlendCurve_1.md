# Curve.CreateBlendCurve Method (Curve, Curve, BlendContinuity, Double, Double)
 

Create a Blend curve between two existing curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve CreateBlendCurve(
	Curve curveA,
	Curve curveB,
	BlendContinuity continuity,
	double bulgeA,
	double bulgeB
)
```

**VB**<br />
``` VB
Public Shared Function CreateBlendCurve ( 
	curveA As Curve,
	curveB As Curve,
	continuity As BlendContinuity,
	bulgeA As Double,
	bulgeB As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to blend from (blending will occur at curve end point).</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to blend to (blending will occur at curve start point).</dd><dt>continuity</dt><dd>Type: <a href="T_Rhino_Geometry_BlendContinuity">Rhino.Geometry.BlendContinuity</a><br />Continuity of blend.</dd><dt>bulgeA</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Bulge factor at curveA end of blend. Values near 1.0 work best.</dd><dt>bulgeB</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Bulge factor at curveB end of blend. Values near 1.0 work best.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />A curve representing the blend between A and B or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateBlendCurve">CreateBlendCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />