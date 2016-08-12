# RTree.CreateMeshFaceTree Method 
 

Constructs a new tree with an element for each face in the mesh. The element id is set to the index of the face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static RTree CreateMeshFaceTree(
	Mesh mesh
)
```

**VB**<br />
``` VB
Public Shared Function CreateMeshFaceTree ( 
	mesh As Mesh
) As RTree
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />A mesh.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_RTree">RTree</a><br />A new tree, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTree">RTree Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />