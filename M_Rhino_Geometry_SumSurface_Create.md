# SumSurface.Create Method 
 

Constructs a new sum surface by extruding a curve A along a path B.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static SumSurface Create(
	Curve curveA,
	Curve curveB
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	curveA As Curve,
	curveB As Curve
) As SumSurface
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The curve used as extrusion profile.</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The curve used as path.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_SumSurface">SumSurface</a><br />A new sum surface on success; null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_SumSurface">SumSurface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />