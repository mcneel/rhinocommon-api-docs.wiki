# Brep.CreatePlanarBreps Method (Curve, Double)
 

Constructs a set of planar breps as outlines by the loops.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreatePlanarBreps(
	Curve inputLoop,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreatePlanarBreps ( 
	inputLoop As Curve,
	tolerance As Double
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>inputLoop</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />A curve that should form the boundaries of the surfaces or polysurfaces.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="tolerance"/> documentation for "M:Rhino.Geometry.Brep.CreatePlanarBreps(Rhino.Geometry.Curve,System.Double)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />An array of Planar Breps.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreatePlanarBreps">CreatePlanarBreps Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />