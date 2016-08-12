# Brep.CreateChamferSurface Method (BrepFace, Point2d, Double, BrepFace, Point2d, Double, Boolean, Boolean, Double, Brep[], Brep[])
 

Creates a ruled surface as a bevel between two input surface edges.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateChamferSurface(
	BrepFace face0,
	Point2d uv0,
	double radius0,
	BrepFace face1,
	Point2d uv1,
	double radius1,
	bool trim,
	bool extend,
	double tolerance,
	out Brep[] outBreps0,
	out Brep[] outBreps1
)
```

**VB**<br />
``` VB
Public Shared Function CreateChamferSurface ( 
	face0 As BrepFace,
	uv0 As Point2d,
	radius0 As Double,
	face1 As BrepFace,
	uv1 As Point2d,
	radius1 As Double,
	trim As Boolean,
	extend As Boolean,
	tolerance As Double,
	<OutAttribute> ByRef outBreps0 As Brep(),
	<OutAttribute> ByRef outBreps1 As Brep()
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>face0</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />First face to chamfer from.</dd><dt>uv0</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />A parameter face0 at the side you want to keep after chamfering.</dd><dt>radius0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance from the intersection of face0 to the edge of the chamfer.</dd><dt>face1</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />Second face to chamfer from.</dd><dt>uv1</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />A parameter face1 at the side you want to keep after chamfering.</dd><dt>radius1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance from the intersection of face1 to the edge of the chamfer.</dd><dt>trim</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the input faces will be trimmed, if false, the input faces will be split.</dd><dt>extend</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then when one input surface is longer than the other, the chamfer surface is extended to the input surface edges.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The tolerance. In in doubt, the the document's model absolute tolerance.</dd><dt>outBreps0</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a>[]<br />The trim or split results of the Brep owned by face0.</dd><dt>outBreps1</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a>[]<br />The trim or split results of the Brep owned by face1.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />Array of Breps if successful.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreateChamferSurface">CreateChamferSurface Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />