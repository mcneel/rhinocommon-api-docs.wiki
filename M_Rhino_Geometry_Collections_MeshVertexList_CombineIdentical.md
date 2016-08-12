# MeshVertexList.CombineIdentical Method 
 

Merges identical vertices.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool CombineIdentical(
	bool ignoreNormals,
	bool ignoreAdditional
)
```

**VB**<br />
``` VB
Public Function CombineIdentical ( 
	ignoreNormals As Boolean,
	ignoreAdditional As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>ignoreNormals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, vertex normals will not be taken into consideration when comparing vertices.</dd><dt>ignoreAdditional</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, texture coordinates, colors, and principal curvatures will not be taken into consideration when comparing vertices.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the mesh is changed, in which case the mesh will have fewer vertices than before.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexList">MeshVertexList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />