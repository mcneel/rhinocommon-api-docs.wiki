# Mesh.CreateFromPlanarBoundary Method (Curve, MeshingParameters, Double)
 

Attempts to construct a mesh from a closed planar curve.RhinoMakePlanarMeshes

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateFromPlanarBoundary(
	Curve boundary,
	MeshingParameters parameters,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromPlanarBoundary ( 
	boundary As Curve,
	parameters As MeshingParameters,
	tolerance As Double
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>boundary</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />must be a closed planar curve.</dd><dt>parameters</dt><dd>Type: <a href="T_Rhino_Geometry_MeshingParameters">Rhino.Geometry.MeshingParameters</a><br />parameters used for creating the mesh.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use during operation.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />New mesh on success or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_CreateFromPlanarBoundary">CreateFromPlanarBoundary Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />