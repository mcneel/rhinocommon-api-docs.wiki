# MeshFaceList.AddFace Method (Int32, Int32, Int32)
 

Appends a new triangular face to the end of the mesh face list.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int AddFace(
	int vertex1,
	int vertex2,
	int vertex3
)
```

**VB**<br />
``` VB
Public Function AddFace ( 
	vertex1 As Integer,
	vertex2 As Integer,
	vertex3 As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>vertex1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of first face corner.</dd><dt>vertex2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of second face corner.</dd><dt>vertex3</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of third face corner.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of the newly added triangle.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshFaceList">MeshFaceList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshFaceList_AddFace">AddFace Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />