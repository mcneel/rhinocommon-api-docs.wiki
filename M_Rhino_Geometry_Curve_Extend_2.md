# Curve.Extend Method (CurveEnd, Double, CurveExtensionStyle)
 

Extends a curve by a specific length.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve Extend(
	CurveEnd side,
	double length,
	CurveExtensionStyle style
)
```

**VB**<br />
``` VB
Public Function Extend ( 
	side As CurveEnd,
	length As Double,
	style As CurveExtensionStyle
) As Curve
```


#### Parameters
&nbsp;<dl><dt>side</dt><dd>Type: <a href="T_Rhino_Geometry_CurveEnd">Rhino.Geometry.CurveEnd</a><br />Curve end to extend.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Length to add to the curve end.</dd><dt>style</dt><dd>Type: <a href="T_Rhino_Geometry_CurveExtensionStyle">Rhino.Geometry.CurveExtensionStyle</a><br />Extension style.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />A curve with extended ends or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Extend">Extend Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />