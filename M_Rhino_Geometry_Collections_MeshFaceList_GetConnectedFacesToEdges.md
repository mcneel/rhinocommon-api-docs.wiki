# MeshFaceList.GetConnectedFacesToEdges Method 
 

Uses startFaceIndex and finds all connected face indexes up to unwelded or naked edges. If treatNonmanifoldLikeUnwelded is true then non-manifold edges will be considered as unwelded or naked

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] GetConnectedFacesToEdges(
	int startFaceIndex,
	bool treatNonmanifoldLikeUnwelded
)
```

**VB**<br />
``` VB
Public Function GetConnectedFacesToEdges ( 
	startFaceIndex As Integer,
	treatNonmanifoldLikeUnwelded As Boolean
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>startFaceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Initial face index</dd><dt>treatNonmanifoldLikeUnwelded</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True means non-manifold edges will be handled like unwelded edges, False means they aren't considered</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />Array of connected face indexes

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshFaceList">MeshFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />