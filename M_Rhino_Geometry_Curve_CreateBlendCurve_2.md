# Curve.CreateBlendCurve Method (Curve, Double, Boolean, BlendContinuity, Curve, Double, Boolean, BlendContinuity)
 

Makes a curve blend between 2 curves at the parameters specified with the directions and continuities specified

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve CreateBlendCurve(
	Curve curve0,
	double t0,
	bool reverse0,
	BlendContinuity continuity0,
	Curve curve1,
	double t1,
	bool reverse1,
	BlendContinuity continuity1
)
```

**VB**<br />
``` VB
Public Shared Function CreateBlendCurve ( 
	curve0 As Curve,
	t0 As Double,
	reverse0 As Boolean,
	continuity0 As BlendContinuity,
	curve1 As Curve,
	t1 As Double,
	reverse1 As Boolean,
	continuity1 As BlendContinuity
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curve0</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />First curve to blend from</dd><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on first curve for blend endpoint</dd><dt>reverse0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, the blend will go in the natural direction of the curve. If true, the blend will go in the opposite direction to the curve</dd><dt>continuity0</dt><dd>Type: <a href="T_Rhino_Geometry_BlendContinuity">Rhino.Geometry.BlendContinuity</a><br />Continuity for the blend at the start</dd><dt>curve1</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Second curve to blend from</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on second curve for blend endpoint</dd><dt>reverse1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, the blend will go in the natural direction of the curve. If true, the blend will go in the opposite direction to the curve</dd><dt>continuity1</dt><dd>Type: <a href="T_Rhino_Geometry_BlendContinuity">Rhino.Geometry.BlendContinuity</a><br />Continuity for the blend at the end</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />The blend curve on success. null on failure

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateBlendCurve">CreateBlendCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />