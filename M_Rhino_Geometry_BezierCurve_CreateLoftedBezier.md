# BezierCurve.CreateLoftedBezier Method (IEnumerable(Point2d))
 

Loft a bezier through a list of points

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static BezierCurve CreateLoftedBezier(
	IEnumerable<Point2d> points
)
```

**VB**<br />
``` VB
Public Shared Function CreateLoftedBezier ( 
	points As IEnumerable(Of Point2d)
) As BezierCurve
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point2d">Point2d</a>)<br />2 or more points to interpolate</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BezierCurve">BezierCurve</a><br />new bezier curve if successful

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BezierCurve">BezierCurve Class</a><br /><a href="Overload_Rhino_Geometry_BezierCurve_CreateLoftedBezier">CreateLoftedBezier Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />