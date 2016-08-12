# MeshVertexNormalList.SetNormals Method 
 

Sets all normal vectors in one go. This method destroys the current normal array if it exists.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetNormals(
	Vector3f[] normals
)
```

**VB**<br />
``` VB
Public Function SetNormals ( 
	normals As Vector3f()
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>normals</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a>[]<br />Normals for the entire mesh.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexNormalList">MeshVertexNormalList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />