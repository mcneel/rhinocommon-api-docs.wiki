# Intersection.MeshRay Method (Mesh, Ray3d)
 

Finds the first intersection of a ray with a mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double MeshRay(
	Mesh mesh,
	Ray3d ray
)
```

**VB**<br />
``` VB
Public Shared Function MeshRay ( 
	mesh As Mesh,
	ray As Ray3d
) As Double
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />A mesh to intersect.</dd><dt>ray</dt><dd>Type: <a href="T_Rhino_Geometry_Ray3d">Rhino.Geometry.Ray3d</a><br />A ray to be casted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />>= 0.0 parameter along ray if successful. < 0.0 if no intersection found.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="Overload_Rhino_Geometry_Intersect_Intersection_MeshRay">MeshRay Overload</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />