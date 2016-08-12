# Curve.ProjectToPlane Method 
 

Constructs a curve by projecting an existing curve to a plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve ProjectToPlane(
	Curve curve,
	Plane plane
)
```

**VB**<br />
``` VB
Public Shared Function ProjectToPlane ( 
	curve As Curve,
	plane As Plane
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />A curve.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A plane.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />The projected curve on success; null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />