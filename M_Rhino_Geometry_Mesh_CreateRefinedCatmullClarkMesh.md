# Mesh.CreateRefinedCatmullClarkMesh Method 
 

Instantiates a new mesh that represents a Catmull-Clark subdivision of the mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateRefinedCatmullClarkMesh(
	Mesh mesh,
	RefinementSettings settings = null
)
```

**VB**<br />
``` VB
Public Shared Function CreateRefinedCatmullClarkMesh ( 
	mesh As Mesh,
	Optional settings As RefinementSettings = Nothing
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />The mesh to subdivide.</dd><dt>settings (Optional)</dt><dd>Type: <a href="T_Rhino_Geometry_MeshRefinements_RefinementSettings">Rhino.Geometry.MeshRefinements.RefinementSettings</a><br />An instance of the settings class, or null for defaults.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new mesh. null is never returned.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />