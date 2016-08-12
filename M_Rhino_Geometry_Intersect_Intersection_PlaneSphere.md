# Intersection.PlaneSphere Method 
 

Intersects a plane with a sphere using exact calculations.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static PlaneSphereIntersection PlaneSphere(
	Plane plane,
	Sphere sphere,
	out Circle intersectionCircle
)
```

**VB**<br />
``` VB
Public Shared Function PlaneSphere ( 
	plane As Plane,
	sphere As Sphere,
	<OutAttribute> ByRef intersectionCircle As Circle
) As PlaneSphereIntersection
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane to intersect.</dd><dt>sphere</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />Sphere to intersect.</dd><dt>intersectionCircle</dt><dd>Type: <a href="T_Rhino_Geometry_Circle">Rhino.Geometry.Circle</a><br />Intersection result.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_PlaneSphereIntersection">PlaneSphereIntersection</a><br />If <a href="T_Rhino_Geometry_Intersect_PlaneSphereIntersection">None</a> is returned, the intersectionCircle has a radius of zero and the center point is the point on the plane closest to the sphere.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />