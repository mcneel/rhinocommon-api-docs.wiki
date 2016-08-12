# MeshTopologyEdgeList.GetEdgesForFace Method (Int32, Boolean[])
 

Gets indices of edges that surround a given face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] GetEdgesForFace(
	int faceIndex,
	out bool[] sameOrientation
)
```

**VB**<br />
``` VB
Public Function GetEdgesForFace ( 
	faceIndex As Integer,
	<OutAttribute> ByRef sameOrientation As Boolean()
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A face index.</dd><dt>sameOrientation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a>[]<br />Same length as returned edge index array. For each edge, the sameOrientation value tells you if the edge orientation matches the face orientation (true), or is reversed (false) compared to it.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />A new array of indices to the topological edges that are connected with the specified face.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshTopologyEdgeList_GetEdgesForFace">GetEdgesForFace Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />