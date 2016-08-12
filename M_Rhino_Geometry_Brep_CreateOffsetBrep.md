# Brep.CreateOffsetBrep Method 
 

Offsets a Brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateOffsetBrep(
	Brep brep,
	double distance,
	bool solid,
	bool extend,
	double tolerance,
	out Brep[] outBlends,
	out Brep[] outWalls
)
```

**VB**<br />
``` VB
Public Shared Function CreateOffsetBrep ( 
	brep As Brep,
	distance As Double,
	solid As Boolean,
	extend As Boolean,
	tolerance As Double,
	<OutAttribute> ByRef outBlends As Brep(),
	<OutAttribute> ByRef outWalls As Brep()
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>brep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />The Brep to offset.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance to offset. This is a signed distance value with respect to face normals and flipped faces.</dd><dt>solid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the function makes a closed solid from the input and offset surfaces by lofting a ruled surface between all of the matching edges.</dd><dt>extend</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the function maintains the sharp corners when the original surfaces have sharps corner. If False, then the function creates fillets at sharp corners in the original surfaces.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The offset tolerance.</dd><dt>outBlends</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a>[]<br />The results of the calculation.</dd><dt>outWalls</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a>[]<br />The results of the calculation.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />Array of Breps if successful. If the function succeeds in offsetting, a single Brep will be returned. Otherwise, the array will contain the offset surfaces, outBlends will contain the set of blends used to fill in gaps (if extend is false), and outWalls will contain the set of wall surfaces that was supposed to join the offset to the original (if solid is true).

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />