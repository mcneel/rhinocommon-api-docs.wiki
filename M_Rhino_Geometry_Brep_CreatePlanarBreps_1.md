# Brep.CreatePlanarBreps Method (Curve)
 

Constructs a set of planar breps as outlines by the loops.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Brep[] CreatePlanarBreps(
	Curve inputLoop
)
```

**VB**<br />
``` VB
Public Shared Function CreatePlanarBreps ( 
	inputLoop As Curve
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>inputLoop</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />A curve that should form the boundaries of the surfaces or polysurfaces.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />An array of Planar Breps.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreatePlanarBreps">CreatePlanarBreps Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />