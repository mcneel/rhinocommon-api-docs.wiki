# Curve.TryGetArc Method (Plane, Arc, Double)
 

Try to convert this curve into an Arc using a custom tolerance.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetArc(
	Plane plane,
	out Arc arc,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function TryGetArc ( 
	plane As Plane,
	<OutAttribute> ByRef arc As Arc,
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane in which the comparison is performed.</dd><dt>arc</dt><dd>Type: <a href="T_Rhino_Geometry_Arc">Rhino.Geometry.Arc</a><br />On success, the Arc will be filled in.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use when checking.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the curve could be converted into an arc within the given plane.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_TryGetArc">TryGetArc Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />