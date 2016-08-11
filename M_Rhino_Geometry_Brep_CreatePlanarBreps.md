# Brep.CreatePlanarBreps Method (CurveList)
 

Constructs a set of planar Breps as outlines by the loops.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Brep[] CreatePlanarBreps(
	CurveList inputLoops
)
```

**VB**<br />
``` VB
Public Shared Function CreatePlanarBreps ( 
	inputLoops As CurveList
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>inputLoops</dt><dd>Type: <a href="T_Rhino_Collections_CurveList">Rhino.Collections.CurveList</a><br />Curve loops that delineate the planar boundaries.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />An array of Planar Breps or null on error.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreatePlanarBreps">CreatePlanarBreps Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />