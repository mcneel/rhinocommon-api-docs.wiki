# Mesh.CreateContourCurves Method (Mesh, Plane)
 

Constructs contour curves for a mesh, sectioned at a plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] CreateContourCurves(
	Mesh meshToContour,
	Plane sectionPlane
)
```

**VB**<br />
``` VB
Public Shared Function CreateContourCurves ( 
	meshToContour As Mesh,
	sectionPlane As Plane
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>meshToContour</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />A mesh to contour.</dd><dt>sectionPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A cutting plane.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of curves. This array can be empty.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_CreateContourCurves">CreateContourCurves Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />