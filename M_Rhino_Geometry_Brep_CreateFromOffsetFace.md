# Brep.CreateFromOffsetFace Method 
 

Offsets a face including trim information to create a new brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep CreateFromOffsetFace(
	BrepFace face,
	double offsetDistance,
	double offsetTolerance,
	bool bothSides,
	bool createSolid
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromOffsetFace ( 
	face As BrepFace,
	offsetDistance As Double,
	offsetTolerance As Double,
	bothSides As Boolean,
	createSolid As Boolean
) As Brep
```


#### Parameters
&nbsp;<dl><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />the face to offset.</dd><dt>offsetDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />An offset distance.</dd><dt>offsetTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Use 0.0 to make a loose offset. Otherwise, the document's absolute tolerance is usually sufficient.</dd><dt>bothSides</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />When true, offset to both sides of the input face.</dd><dt>createSolid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />When true, make a solid object.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A new brep if successful. The brep can be disjoint if bothSides is true and createSolid is false, or if createSolid is true and connecting the offsets with side surfaces fails. null if unsuccessful.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />