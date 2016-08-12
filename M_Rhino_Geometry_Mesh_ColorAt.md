# Mesh.ColorAt Method (MeshPoint)
 

Evaluate a mesh color at a set of barycentric coordinates.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Color ColorAt(
	MeshPoint meshPoint
)
```

**VB**<br />
``` VB
Public Function ColorAt ( 
	meshPoint As MeshPoint
) As Color
```


#### Parameters
&nbsp;<dl><dt>meshPoint</dt><dd>Type: <a href="T_Rhino_Geometry_MeshPoint">Rhino.Geometry.MeshPoint</a><br />MeshPoint instance contiaining a valid Face Index and Barycentric coordinates.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a><br />The interpolated vertex color on the mesh or Color.Transparent if the faceIndex is not valid, if the barycentric coordinates could not be evaluated, or if there are no colors defined on the mesh.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_ColorAt">ColorAt Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />