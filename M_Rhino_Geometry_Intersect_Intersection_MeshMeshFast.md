# Intersection.MeshMeshFast Method 
 

Quickly intersects two meshes. Overlaps and near misses are ignored.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Line[] MeshMeshFast(
	Mesh meshA,
	Mesh meshB
)
```

**VB**<br />
``` VB
Public Shared Function MeshMeshFast ( 
	meshA As Mesh,
	meshB As Mesh
) As Line()
```


#### Parameters
&nbsp;<dl><dt>meshA</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />First mesh for intersection.</dd><dt>meshB</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />Second mesh for intersection.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Line">Line</a>[]<br />An array of intersection line segments.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />