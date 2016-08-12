# Intersection.MeshRay Method (Mesh, Ray3d, Int32[])
 

Finds the first intersection of a ray with a mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double MeshRay(
	Mesh mesh,
	Ray3d ray,
	out int[] meshFaceIndices
)
```

**VB**<br />
``` VB
Public Shared Function MeshRay ( 
	mesh As Mesh,
	ray As Ray3d,
	<OutAttribute> ByRef meshFaceIndices As Integer()
) As Double
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />A mesh to intersect.</dd><dt>ray</dt><dd>Type: <a href="T_Rhino_Geometry_Ray3d">Rhino.Geometry.Ray3d</a><br />A ray to be casted.</dd><dt>meshFaceIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />faces on mesh that ray intersects.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />>= 0.0 parameter along ray if successful. < 0.0 if no intersection found.

## Remarks
The ray may intersect more than one face in cases where the ray hits the edge between two faces or the vertex corner shared by multiple faces.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="Overload_Rhino_Geometry_Intersect_Intersection_MeshRay">MeshRay Overload</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />