# Curve.ExtendOnSurface Method (CurveEnd, Surface)
 

Extends a curve on a surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Curve ExtendOnSurface(
	CurveEnd side,
	Surface surface
)
```

**VB**<br />
``` VB
Public Function ExtendOnSurface ( 
	side As CurveEnd,
	surface As Surface
) As Curve
```


#### Parameters
&nbsp;<dl><dt>side</dt><dd>Type: <a href="T_Rhino_Geometry_CurveEnd">Rhino.Geometry.CurveEnd</a><br />The end of the curve to extend.</dd><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />Surface that contains the curve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />New extended curve result on success, null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ExtendOnSurface">ExtendOnSurface Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />