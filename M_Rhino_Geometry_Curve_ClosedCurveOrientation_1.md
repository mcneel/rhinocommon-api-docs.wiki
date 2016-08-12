# Curve.ClosedCurveOrientation Method (Plane)
 

Determines the orientation (counterclockwise or clockwise) of a closed, planar curve in a given plane. Only works with simple (no self intersections) closed, planar curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public CurveOrientation ClosedCurveOrientation(
	Plane plane
)
```

**VB**<br />
``` VB
Public Function ClosedCurveOrientation ( 
	plane As Plane
) As CurveOrientation
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />The plane in which to solve the orientation.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_CurveOrientation">CurveOrientation</a><br />The orientation of this curve in the given plane.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ClosedCurveOrientation">ClosedCurveOrientation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />