# Curve.Offset Method (Point3d, Vector3d, Double, Double, CurveOffsetCornerStyle)
 

Offsets this curve. If you have a nice offset, then there will be one entry in the array. If the original curve had kinks or the offset curve had self intersections, you will get multiple segments in the offset_curves[] array.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve[] Offset(
	Point3d directionPoint,
	Vector3d normal,
	double distance,
	double tolerance,
	CurveOffsetCornerStyle cornerStyle
)
```

**VB**<br />
``` VB
Public Function Offset ( 
	directionPoint As Point3d,
	normal As Vector3d,
	distance As Double,
	tolerance As Double,
	cornerStyle As CurveOffsetCornerStyle
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>directionPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point that indicates the direction of the offset.</dd><dt>normal</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />The normal to the offset plane.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The positive or negative distance to offset.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The offset or fitting tolerance.</dd><dt>cornerStyle</dt><dd>Type: <a href="T_Rhino_Geometry_CurveOffsetCornerStyle">Rhino.Geometry.CurveOffsetCornerStyle</a><br />Corner style for offset kinks.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Offset curves on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Offset">Offset Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />