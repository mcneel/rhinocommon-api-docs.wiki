# Curve.CreateSoftEditCurve Method 
 

Creates a soft edited curve from an exising curve using a smooth field of influence.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve CreateSoftEditCurve(
	Curve curve,
	double t,
	Vector3d delta,
	double length,
	bool fixEnds
)
```

**VB**<br />
``` VB
Public Shared Function CreateSoftEditCurve ( 
	curve As Curve,
	t As Double,
	delta As Vector3d,
	length As Double,
	fixEnds As Boolean
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The curve to soft edit.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A parameter on the curve to move from. This location on the curve is moved, and the move is smoothly tapered off with increasing distance along the curve from this parameter.</dd><dt>delta</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />The direction and magitude, or maximum distance, of the move.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance along the curve from the editing point over which the strength of the editing falls off smoothly.</dd><dt>fixEnds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="fixEnds"/> documentation for "M:Rhino.Geometry.Curve.CreateSoftEditCurve(Rhino.Geometry.Curve,System.Double,Rhino.Geometry.Vector3d,System.Double,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />The soft edited curve if successful. null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />