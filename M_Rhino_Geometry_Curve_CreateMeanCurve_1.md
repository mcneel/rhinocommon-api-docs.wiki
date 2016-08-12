# Curve.CreateMeanCurve Method (Curve, Curve, Double)
 

Constructs a mean, or average, curve from two curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve CreateMeanCurve(
	Curve curveA,
	Curve curveB,
	double angleToleranceRadians
)
```

**VB**<br />
``` VB
Public Shared Function CreateMeanCurve ( 
	curveA As Curve,
	curveB As Curve,
	angleToleranceRadians As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />A first curve.</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />A second curve.</dd><dt>angleToleranceRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The angle tolerance, in radians, used to match kinks between curves. If you are unsure how to set this parameter, then either use the document's angle tolerance RhinoDoc.AngleToleranceRadians, or the default value (RhinoMath.UnsetValue)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />The average curve, or null on error.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If curveA or curveB are null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateMeanCurve">CreateMeanCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />