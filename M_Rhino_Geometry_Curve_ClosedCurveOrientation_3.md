# Curve.ClosedCurveOrientation Method (Vector3d)
 

Determines the orientation (counterclockwise or clockwise) of a closed, planar curve in a given plane. Only works with simple (no self intersections) closed, planar curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public CurveOrientation ClosedCurveOrientation(
	Vector3d upDirection
)
```

**VB**<br />
``` VB
Public Function ClosedCurveOrientation ( 
	upDirection As Vector3d
) As CurveOrientation
```


#### Parameters
&nbsp;<dl><dt>upDirection</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector that is considered "up".</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_CurveOrientation">CurveOrientation</a><br />The orientation of this curve with respect to a defined up direction.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ClosedCurveOrientation">ClosedCurveOrientation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />