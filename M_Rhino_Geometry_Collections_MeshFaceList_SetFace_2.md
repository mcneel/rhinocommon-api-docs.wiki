# MeshFaceList.SetFace Method (Int32, Int32, Int32, Int32, Int32)
 

Sets a quadrangular face at a specific index of the mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetFace(
	int index,
	int vertex1,
	int vertex2,
	int vertex3,
	int vertex4
)
```

**VB**<br />
``` VB
Public Function SetFace ( 
	index As Integer,
	vertex1 As Integer,
	vertex2 As Integer,
	vertex3 As Integer,
	vertex4 As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A position in the list.</dd><dt>vertex1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The first vertex index.</dd><dt>vertex2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The second vertex index.</dd><dt>vertex3</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The third vertex index.</dd><dt>vertex4</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The fourth vertex index.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded, otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshFaceList">MeshFaceList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshFaceList_SetFace">SetFace Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />