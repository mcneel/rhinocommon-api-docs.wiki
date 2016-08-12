# Mesh.PointAt Method (MeshPoint)
 

Evaluate a mesh at a set of barycentric coordinates.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d PointAt(
	MeshPoint meshPoint
)
```

**VB**<br />
``` VB
Public Function PointAt ( 
	meshPoint As MeshPoint
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>meshPoint</dt><dd>Type: <a href="T_Rhino_Geometry_MeshPoint">Rhino.Geometry.MeshPoint</a><br />MeshPoint instance contiaining a valid Face Index and Barycentric coordinates.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />A Point on the mesh or Point3d.Unset if the faceIndex is not valid or if the barycentric coordinates could not be evaluated.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_PointAt">PointAt Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />