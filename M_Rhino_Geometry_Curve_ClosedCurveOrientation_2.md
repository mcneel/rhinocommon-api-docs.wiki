# Curve.ClosedCurveOrientation Method (Transform)
 

Determines the orientation (counterclockwise or clockwise) of a closed, planar curve. Only works with simple (no self intersections) closed, planar curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public CurveOrientation ClosedCurveOrientation(
	Transform xform
)
```

**VB**<br />
``` VB
Public Function ClosedCurveOrientation ( 
	xform As Transform
) As CurveOrientation
```


#### Parameters
&nbsp;<dl><dt>xform</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Transformation to map the curve to the world xy plane.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_CurveOrientation">CurveOrientation</a><br />The orientation of this curve in the world xy-plane.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ClosedCurveOrientation">ClosedCurveOrientation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />