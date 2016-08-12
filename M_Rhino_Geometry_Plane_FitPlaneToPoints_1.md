# Plane.FitPlaneToPoints Method (IEnumerable(Point3d), Plane, Double)
 

Fit a plane through a collection of points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static PlaneFitResult FitPlaneToPoints(
	IEnumerable<Point3d> points,
	out Plane plane,
	out double maximumDeviation
)
```

**VB**<br />
``` VB
Public Shared Function FitPlaneToPoints ( 
	points As IEnumerable(Of Point3d),
	<OutAttribute> ByRef plane As Plane,
	<OutAttribute> ByRef maximumDeviation As Double
) As PlaneFitResult
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Points to fit to.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Resulting plane.</dd><dt>maximumDeviation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance from the furthest point to the plane.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_PlaneFitResult">PlaneFitResult</a><br />A value indicating the result of the operation.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Plane">Plane Structure</a><br /><a href="Overload_Rhino_Geometry_Plane_FitPlaneToPoints">FitPlaneToPoints Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />