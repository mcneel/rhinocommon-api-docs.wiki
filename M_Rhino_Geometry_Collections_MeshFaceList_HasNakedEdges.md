# MeshFaceList.HasNakedEdges Method 
 

Returns true if at least one of the face edges are not topologically connected to any other faces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool HasNakedEdges(
	int faceIndex
)
```

**VB**<br />
``` VB
Public Function HasNakedEdges ( 
	faceIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A face index.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if that face makes the mesh open, otherwise false.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshFaceList">MeshFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />