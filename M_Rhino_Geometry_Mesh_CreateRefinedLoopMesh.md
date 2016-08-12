# Mesh.CreateRefinedLoopMesh Method 
 

Instantiates a new mesh that represents a Loop subdivision of the mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateRefinedLoopMesh(
	Mesh mesh,
	LoopFormula formula = LoopFormula.WarrenWeimer,
	RefinementSettings settings = null
)
```

**VB**<br />
``` VB
Public Shared Function CreateRefinedLoopMesh ( 
	mesh As Mesh,
	Optional formula As LoopFormula = LoopFormula.WarrenWeimer,
	Optional settings As RefinementSettings = Nothing
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />The mesh to subdivide.</dd><dt>formula (Optional)</dt><dd>Type: <a href="T_Rhino_Geometry_MeshRefinements_LoopFormula">Rhino.Geometry.MeshRefinements.LoopFormula</a><br />The Loop subdivision formula.</dd><dt>settings (Optional)</dt><dd>Type: <a href="T_Rhino_Geometry_MeshRefinements_RefinementSettings">Rhino.Geometry.MeshRefinements.RefinementSettings</a><br />An instance of the settings class, or null for defaults.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new mesh. null is never returned.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />