# Curve.CreateBooleanIntersection Method (Curve, Curve)
 

**Note: This API is now obsolete.**

Calculates the boolean intersection of two closed, planar curves. Note, curves must be co-planar.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use version that takes tolerance as input")]
public static Curve[] CreateBooleanIntersection(
	Curve curveA,
	Curve curveB
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use version that takes tolerance as input")>
Public Shared Function CreateBooleanIntersection ( 
	curveA As Curve,
	curveB As Curve
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The first closed, planar curve.</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The second closed, planar curve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Result curves on success, empty array if no intersection could be calculated.

## Version Information


####  
Supported in: 5D58w<br />Obsolete (compiler warning) in 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateBooleanIntersection">CreateBooleanIntersection Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />