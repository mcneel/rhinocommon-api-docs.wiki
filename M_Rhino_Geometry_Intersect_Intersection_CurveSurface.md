# Intersection.CurveSurface Method (Curve, Interval, Surface, Double, Double)
 

Intersects a (sub)curve and a surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static CurveIntersections CurveSurface(
	Curve curve,
	Interval curveDomain,
	Surface surface,
	double tolerance,
	double overlapTolerance
)
```

**VB**<br />
``` VB
Public Shared Function CurveSurface ( 
	curve As Curve,
	curveDomain As Interval,
	surface As Surface,
	tolerance As Double,
	overlapTolerance As Double
) As CurveIntersections
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve for intersection.</dd><dt>curveDomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Domain of surbcurve to take into consideration for Intersections.</dd><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />Surface for intersection.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Intersection tolerance. If the curve approaches the surface to within tolerance, an intersection is assumed.</dd><dt>overlapTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The tolerance with which the curves are tested.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_CurveIntersections">CurveIntersections</a><br />A collection of intersection events.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="Overload_Rhino_Geometry_Intersect_Intersection_CurveSurface">CurveSurface Overload</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />