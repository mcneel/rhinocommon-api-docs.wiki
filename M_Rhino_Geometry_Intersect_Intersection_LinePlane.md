# Intersection.LinePlane Method 
 

Intersects a line and a plane. This function only returns true if the intersection result is a single point (i.e. if the line is coincident with the plane then no intersection is assumed).

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool LinePlane(
	Line line,
	Plane plane,
	out double lineParameter
)
```

**VB**<br />
``` VB
Public Shared Function LinePlane ( 
	line As Line,
	plane As Plane,
	<OutAttribute> ByRef lineParameter As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>line</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />Line for intersection.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane to intersect.</dd><dt>lineParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on line where intersection occurs. If the parameter is not within the {0, 1} Interval then the finite segment does not intersect the plane.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />