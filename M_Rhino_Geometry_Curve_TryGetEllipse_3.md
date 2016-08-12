# Curve.TryGetEllipse Method (Plane, Ellipse, Double)
 

Try to convert this curve into an Ellipse using a custom tolerance.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetEllipse(
	Plane plane,
	out Ellipse ellipse,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function TryGetEllipse ( 
	plane As Plane,
	<OutAttribute> ByRef ellipse As Ellipse,
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane in which the comparison is performed.</dd><dt>ellipse</dt><dd>Type: <a href="T_Rhino_Geometry_Ellipse">Rhino.Geometry.Ellipse</a><br />On success, the Ellipse will be filled in.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use when checking.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the curve could be converted into an Ellipse within the given plane.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_TryGetEllipse">TryGetEllipse Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />