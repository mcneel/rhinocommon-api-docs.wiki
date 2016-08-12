# Brep.Trim Method (Brep, Double)
 

Trims a brep with an oriented cutter. The parts of the brep that lie inside (opposite the normal) of the cutter are retained while the parts to the outside (in the direction of the normal) are discarded. If the Cutter is closed, then a connected component of the Brep that does not intersect the cutter is kept if and only if it is contained in the inside of cutter. That is the region bounded by cutter opposite from the normal of cutter, If cutter is not closed all these components are kept.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep[] Trim(
	Brep cutter,
	double intersectionTolerance
)
```

**VB**<br />
``` VB
Public Function Trim ( 
	cutter As Brep,
	intersectionTolerance As Double
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>cutter</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />A cutting brep.</dd><dt>intersectionTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A tolerance value with which to compute intersections.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />This Brep is not modified, the trim results are returned in an array.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_Trim">Trim Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />