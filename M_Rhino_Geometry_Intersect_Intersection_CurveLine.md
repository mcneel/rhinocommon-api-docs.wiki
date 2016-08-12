# Intersection.CurveLine Method 
 

Intersects a curve and an infinite line.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static CurveIntersections CurveLine(
	Curve curve,
	Line line,
	double tolerance,
	double overlapTolerance
)
```

**VB**<br />
``` VB
Public Shared Function CurveLine ( 
	curve As Curve,
	line As Line,
	tolerance As Double,
	overlapTolerance As Double
) As CurveIntersections
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve for intersection.</dd><dt>line</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />Infinite line to intesect.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Intersection tolerance. If the curves approach each other to within tolerance, an intersection is assumed.</dd><dt>overlapTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The tolerance with which the curves are tested.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_CurveIntersections">CurveIntersections</a><br />A collection of intersection events.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />