# MeshFace.IsValid Method (Int32)
 

Gets a value indicating whether or not this mesh face is considered to be valid. Unlike the simple IsValid function, this function takes upper bound indices into account.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsValid(
	int vertexCount
)
```

**VB**<br />
``` VB
Public Function IsValid ( 
	vertexCount As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>vertexCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of vertices in the mesh that this face is a part of.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the face is considered valid, false if not.

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshFace">MeshFace Structure</a><br /><a href="Overload_Rhino_Geometry_MeshFace_IsValid">IsValid Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />