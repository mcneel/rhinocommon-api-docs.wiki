# Intersection.CurveSelf Method 
 

Finds the places where a curve intersects itself.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static CurveIntersections CurveSelf(
	Curve curve,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CurveSelf ( 
	curve As Curve,
	tolerance As Double
) As CurveIntersections
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve for self-intersections.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Intersection tolerance. If the curve approaches itself to within tolerance, an intersection is assumed.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_CurveIntersections">CurveIntersections</a><br />A collection of intersection events.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />