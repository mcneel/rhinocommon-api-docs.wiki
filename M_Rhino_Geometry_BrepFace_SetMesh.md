# BrepFace.SetMesh Method 
 

Sets a reference to a specified type of mesh for this brep face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetMesh(
	MeshType meshType,
	Mesh mesh
)
```

**VB**<br />
``` VB
Public Function SetMesh ( 
	meshType As MeshType,
	mesh As Mesh
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>meshType</dt><dd>Type: <a href="T_Rhino_Geometry_MeshType">Rhino.Geometry.MeshType</a><br />The mesh type.</dd><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />The new mesh.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />