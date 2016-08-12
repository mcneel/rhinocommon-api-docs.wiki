# MeshVertexList.SetVertex Method (Int32, Point3f)
 

Sets or adds a vertex to the Vertex List. 
If [index] is less than [Count], the existing vertex at [index] will be modified.

If [index] equals [Count], a new vertex is appended to the end of the vertex list.

If [index] is larger than [Count], the function will return false.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetVertex(
	int index,
	Point3f vertex
)
```

**VB**<br />
``` VB
Public Function SetVertex ( 
	index As Integer,
	vertex As Point3f
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of vertex to set.</dd><dt>vertex</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />Vertex location.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexList">MeshVertexList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshVertexList_SetVertex">SetVertex Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />