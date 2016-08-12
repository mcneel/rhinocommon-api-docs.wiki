# Intersection.PlaneCircle Method 
 

Intersects a plane with a circle using exact calculations.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static PlaneCircleIntersection PlaneCircle(
	Plane plane,
	Circle circle,
	out double firstCircleParameter,
	out double secondCircleParameter
)
```

**VB**<br />
``` VB
Public Shared Function PlaneCircle ( 
	plane As Plane,
	circle As Circle,
	<OutAttribute> ByRef firstCircleParameter As Double,
	<OutAttribute> ByRef secondCircleParameter As Double
) As PlaneCircleIntersection
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane to intersect.</dd><dt>circle</dt><dd>Type: <a href="T_Rhino_Geometry_Circle">Rhino.Geometry.Circle</a><br />Circe to intersect.</dd><dt>firstCircleParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />First intersection parameter on circle if successful or RhinoMath.UnsetValue if not.</dd><dt>secondCircleParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Second intersection parameter on circle if successful or RhinoMath.UnsetValue if not.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_PlaneCircleIntersection">PlaneCircleIntersection</a><br />The type of intersection that occured.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />