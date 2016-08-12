# Surface.IsIsoparametric Method (Curve, Interval)
 

Determines if a 2D curve is iso-parameteric in the parameter space of this surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public IsoStatus IsIsoparametric(
	Curve curve,
	Interval curveDomain
)
```

**VB**<br />
``` VB
Public Function IsIsoparametric ( 
	curve As Curve,
	curveDomain As Interval
) As IsoStatus
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to test.</dd><dt>curveDomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Sub domain of the curve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_IsoStatus">IsoStatus</a><br />IsoStatus flag describing the iso-parametric relationship between the surface and the curve.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_IsIsoparametric">IsIsoparametric Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />