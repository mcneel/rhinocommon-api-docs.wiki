# Intersection.PlanePlanePlane Method 
 

Intersects three planes to find the single point they all share.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool PlanePlanePlane(
	Plane planeA,
	Plane planeB,
	Plane planeC,
	out Point3d intersectionPoint
)
```

**VB**<br />
``` VB
Public Shared Function PlanePlanePlane ( 
	planeA As Plane,
	planeB As Plane,
	planeC As Plane,
	<OutAttribute> ByRef intersectionPoint As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>planeA</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />First plane for intersection.</dd><dt>planeB</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Second plane for intersection.</dd><dt>planeC</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Third plane for intersection.</dd><dt>intersectionPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point where all three planes converge.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure. If at least two out of the three planes are parallel or coincident, failure is assumed.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />