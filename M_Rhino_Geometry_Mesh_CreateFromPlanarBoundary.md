# Mesh.CreateFromPlanarBoundary Method (Curve, MeshingParameters)
 

**Note: This API is now obsolete.**

Attempts to construct a mesh from a closed planar curve.RhinoMakePlanarMeshes

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use version that takes a tolerance parameter instead")]
public static Mesh CreateFromPlanarBoundary(
	Curve boundary,
	MeshingParameters parameters
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use version that takes a tolerance parameter instead")>
Public Shared Function CreateFromPlanarBoundary ( 
	boundary As Curve,
	parameters As MeshingParameters
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>boundary</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />must be a closed planar curve.</dd><dt>parameters</dt><dd>Type: <a href="T_Rhino_Geometry_MeshingParameters">Rhino.Geometry.MeshingParameters</a><br />parameters used for creating the mesh.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />New mesh on success or null on failure.

## Version Information


####  
Supported in: 5D58w<br />Obsolete (compiler warning) in 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_CreateFromPlanarBoundary">CreateFromPlanarBoundary Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />