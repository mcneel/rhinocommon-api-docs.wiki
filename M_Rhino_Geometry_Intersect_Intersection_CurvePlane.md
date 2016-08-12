# Intersection.CurvePlane Method 
 

Intersects a curve with an (infinite) plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static CurveIntersections CurvePlane(
	Curve curve,
	Plane plane,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CurvePlane ( 
	curve As Curve,
	plane As Plane,
	tolerance As Double
) As CurveIntersections
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to intersect.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane to intersect with.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use during intersection.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_CurveIntersections">CurveIntersections</a><br />A list of intersection events or null if no intersections were recorded.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />