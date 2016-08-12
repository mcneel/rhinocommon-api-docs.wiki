# Curve.Extend Method (CurveEnd, CurveExtensionStyle, Point3d)
 

Extends a curve to a point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve Extend(
	CurveEnd side,
	CurveExtensionStyle style,
	Point3d endPoint
)
```

**VB**<br />
``` VB
Public Function Extend ( 
	side As CurveEnd,
	style As CurveExtensionStyle,
	endPoint As Point3d
) As Curve
```


#### Parameters
&nbsp;<dl><dt>side</dt><dd>Type: <a href="T_Rhino_Geometry_CurveEnd">Rhino.Geometry.CurveEnd</a><br />The end of the curve to extend.</dd><dt>style</dt><dd>Type: <a href="T_Rhino_Geometry_CurveExtensionStyle">Rhino.Geometry.CurveExtensionStyle</a><br />The style or type of extension to use.</dd><dt>endPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A new end point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />New extended curve result on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Extend">Extend Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />