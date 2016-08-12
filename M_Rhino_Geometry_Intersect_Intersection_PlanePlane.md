# Intersection.PlanePlane Method 
 

Intersects two planes and return the intersection line. If the planes are parallel or coincident, no intersection is assumed.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool PlanePlane(
	Plane planeA,
	Plane planeB,
	out Line intersectionLine
)
```

**VB**<br />
``` VB
Public Shared Function PlanePlane ( 
	planeA As Plane,
	planeB As Plane,
	<OutAttribute> ByRef intersectionLine As Line
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>planeA</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />First plane for intersection.</dd><dt>planeB</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Second plane for intersection.</dd><dt>intersectionLine</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />If this function returns true, the intersectionLine parameter will return the line where the planes intersect.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />