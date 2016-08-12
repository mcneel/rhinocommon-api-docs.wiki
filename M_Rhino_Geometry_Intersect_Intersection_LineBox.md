# Intersection.LineBox Method (Line, BoundingBox, Double, Interval)
 

Intersects an infinite line and an axis aligned bounding box.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool LineBox(
	Line line,
	BoundingBox box,
	double tolerance,
	out Interval lineParameters
)
```

**VB**<br />
``` VB
Public Shared Function LineBox ( 
	line As Line,
	box As BoundingBox,
	tolerance As Double,
	<OutAttribute> ByRef lineParameters As Interval
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>line</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />Line for intersection.</dd><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />BoundingBox to intersect.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If tolerance > 0.0, then the intersection is performed against a box that has each side moved out by tolerance.</dd><dt>lineParameters</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The chord from line.PointAt(lineParameters.T0) to line.PointAt(lineParameters.T1) is the intersection.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the line intersects the box, false if no intersection occurs.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="Overload_Rhino_Geometry_Intersect_Intersection_LineBox">LineBox Overload</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />