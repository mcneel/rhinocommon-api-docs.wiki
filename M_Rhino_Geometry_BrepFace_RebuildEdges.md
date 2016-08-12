# BrepFace.RebuildEdges Method 
 

Rebuild the edges used by a face so they lie on the surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool RebuildEdges(
	double tolerance,
	bool rebuildSharedEdges,
	bool rebuildVertices
)
```

**VB**<br />
``` VB
Public Function RebuildEdges ( 
	tolerance As Double,
	rebuildSharedEdges As Boolean,
	rebuildVertices As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance for fitting 3d edge curves.</dd><dt>rebuildSharedEdges</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if false and and edge is used by this face and a neighbor, then the edge will be skipped.</dd><dt>rebuildVertices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, vertex locations are updated to lie on the surface.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />