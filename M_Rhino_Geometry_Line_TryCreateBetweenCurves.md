# Line.TryCreateBetweenCurves Method 
 

Creates a line segment between a pair of curves such that the line segment is either tangent or perpendicular to each of the curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool TryCreateBetweenCurves(
	Curve curve0,
	Curve curve1,
	ref double t0,
	ref double t1,
	bool perpendicular0,
	bool perpendicular1,
	out Line line
)
```

**VB**<br />
``` VB
Public Shared Function TryCreateBetweenCurves ( 
	curve0 As Curve,
	curve1 As Curve,
	ByRef t0 As Double,
	ByRef t1 As Double,
	perpendicular0 As Boolean,
	perpendicular1 As Boolean,
	<OutAttribute> ByRef line As Line
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>curve0</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The first curve.</dd><dt>curve1</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The second curve.</dd><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter value of point on curve0. Seed value at input and solution at output.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter value of point on curve 0. Seed value at input and solution at output.</dd><dt>perpendicular0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Find line Perpendicuar to (true) or tangent to (false) curve0.</dd><dt>perpendicular1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Find line Perpendicuar to (true) or tangent to (false) curve1.</dd><dt>line</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />The line segment if successful.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Line">Line Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />