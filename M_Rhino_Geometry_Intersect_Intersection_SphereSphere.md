# Intersection.SphereSphere Method 
 

Intersects two spheres using exact calculations.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static SphereSphereIntersection SphereSphere(
	Sphere sphereA,
	Sphere sphereB,
	out Circle intersectionCircle
)
```

**VB**<br />
``` VB
Public Shared Function SphereSphere ( 
	sphereA As Sphere,
	sphereB As Sphere,
	<OutAttribute> ByRef intersectionCircle As Circle
) As SphereSphereIntersection
```


#### Parameters
&nbsp;<dl><dt>sphereA</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />First sphere to intersect.</dd><dt>sphereB</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />Second sphere to intersect.</dd><dt>intersectionCircle</dt><dd>Type: <a href="T_Rhino_Geometry_Circle">Rhino.Geometry.Circle</a><br />If intersection is a point, then that point will be the center, radius 0.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_SphereSphereIntersection">SphereSphereIntersection</a><br />The intersection type.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />