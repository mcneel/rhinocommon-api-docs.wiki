# Curve.ExtendByLine Method 
 

Extends a curve by a line until it intersects a collection of objects.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve ExtendByLine(
	CurveEnd side,
	IEnumerable<GeometryBase> geometry
)
```

**VB**<br />
``` VB
Public Function ExtendByLine ( 
	side As CurveEnd,
	geometry As IEnumerable(Of GeometryBase)
) As Curve
```


#### Parameters
&nbsp;<dl><dt>side</dt><dd>Type: <a href="T_Rhino_Geometry_CurveEnd">Rhino.Geometry.CurveEnd</a><br />The end of the curve to extend.</dd><dt>geometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>)<br />A collection of objects. Allowable object types are Curve, Surface, Brep.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />New extended curve result on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />