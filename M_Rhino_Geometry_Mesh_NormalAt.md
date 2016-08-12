# Mesh.NormalAt Method (MeshPoint)
 

Evaluate a mesh normal at a set of barycentric coordinates.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Vector3d NormalAt(
	MeshPoint meshPoint
)
```

**VB**<br />
``` VB
Public Function NormalAt ( 
	meshPoint As MeshPoint
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>meshPoint</dt><dd>Type: <a href="T_Rhino_Geometry_MeshPoint">Rhino.Geometry.MeshPoint</a><br />MeshPoint instance contiaining a valid Face Index and Barycentric coordinates.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />A Normal vector to the mesh or Vector3d.Unset if the faceIndex is not valid or if the barycentric coordinates could not be evaluated.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_NormalAt">NormalAt Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />