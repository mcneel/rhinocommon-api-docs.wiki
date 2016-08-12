# Curve.CreateInterpolatedCurve Method (IEnumerable(Point3d), Int32)
 

Interpolates a sequence of points. Used by InterpCurve Command This routine works best when degree=3.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve CreateInterpolatedCurve(
	IEnumerable<Point3d> points,
	int degree
)
```

**VB**<br />
``` VB
Public Shared Function CreateInterpolatedCurve ( 
	points As IEnumerable(Of Point3d),
	degree As Integer
) As Curve
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Points to interpolate (Count must be >= 2)</dd><dt>degree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The degree of the curve >=1. Degree must be odd.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />interpolated curve on success. null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateInterpolatedCurve">CreateInterpolatedCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />