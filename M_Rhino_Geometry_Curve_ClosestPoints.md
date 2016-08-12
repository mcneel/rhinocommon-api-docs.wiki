# Curve.ClosestPoints Method (Curve, Point3d, Point3d)
 

Gets closest points between this and another curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ClosestPoints(
	Curve otherCurve,
	out Point3d pointOnThisCurve,
	out Point3d pointOnOtherCurve
)
```

**VB**<br />
``` VB
Public Function ClosestPoints ( 
	otherCurve As Curve,
	<OutAttribute> ByRef pointOnThisCurve As Point3d,
	<OutAttribute> ByRef pointOnOtherCurve As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>otherCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The other curve.</dd><dt>pointOnThisCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The point on this curve. This out parameter is assigned during this call.</dd><dt>pointOnOtherCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The point on other curve. This out parameter is assigned during this call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success; false on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ClosestPoints">ClosestPoints Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />