# Curve.SimplifyEnd Method 
 

Same as SimplifyCurve, but simplifies only the last two segments at "side" end.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Curve SimplifyEnd(
	CurveEnd end,
	CurveSimplifyOptions options,
	double distanceTolerance,
	double angleToleranceRadians
)
```

**VB**<br />
``` VB
Public Function SimplifyEnd ( 
	end As CurveEnd,
	options As CurveSimplifyOptions,
	distanceTolerance As Double,
	angleToleranceRadians As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>end</dt><dd>Type: <a href="T_Rhino_Geometry_CurveEnd">Rhino.Geometry.CurveEnd</a><br />If CurveEnd.Start the function simplifies the last two start side segments, otherwise if CurveEnd.End the last two end side segments are simplified.</dd><dt>options</dt><dd>Type: <a href="T_Rhino_Geometry_CurveSimplifyOptions">Rhino.Geometry.CurveSimplifyOptions</a><br />Simplification options.</dd><dt>distanceTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A distance tolerance for the simplification.</dd><dt>angleToleranceRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />An angle tolerance for the simplification.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />New simplified curve on success, null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />