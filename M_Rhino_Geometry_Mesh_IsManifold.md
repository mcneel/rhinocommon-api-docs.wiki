# Mesh.IsManifold Method 
 

Gets a value indicating whether or not the mesh is manifold. A manifold mesh does not have any edge that borders more than two faces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsManifold(
	bool topologicalTest,
	out bool isOriented,
	out bool hasBoundary
)
```

**VB**<br />
``` VB
Public Function IsManifold ( 
	topologicalTest As Boolean,
	<OutAttribute> ByRef isOriented As Boolean,
	<OutAttribute> ByRef hasBoundary As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>topologicalTest</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the query treats coincident vertices as the same.</dd><dt>isOriented</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />isOriented will be set to true if the mesh is a manifold and adjacent faces have compatible face normals.</dd><dt>hasBoundary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />hasBoundary will be set to true if the mesh is a manifold and there is at least one "edge" with no more than one adjacent face.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if every mesh "edge" has at most two adjacent faces.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />