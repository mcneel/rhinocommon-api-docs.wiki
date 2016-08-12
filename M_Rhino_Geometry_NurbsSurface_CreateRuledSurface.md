# NurbsSurface.CreateRuledSurface Method 
 

Constructs a ruled surface between two curves. Curves must share the same knot-vector.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsSurface CreateRuledSurface(
	Curve curveA,
	Curve curveB
)
```

**VB**<br />
``` VB
Public Shared Function CreateRuledSurface ( 
	curveA As Curve,
	curveB As Curve
) As NurbsSurface
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />First curve.</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Second curve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface</a><br />A ruled surface on success or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />