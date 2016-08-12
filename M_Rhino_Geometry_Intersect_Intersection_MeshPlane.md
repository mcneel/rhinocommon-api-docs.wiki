# Intersection.MeshPlane Method (Mesh, Plane)
 

Intersects a mesh with an (infinite) plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Polyline[] MeshPlane(
	Mesh mesh,
	Plane plane
)
```

**VB**<br />
``` VB
Public Shared Function MeshPlane ( 
	mesh As Mesh,
	plane As Plane
) As Polyline()
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />Mesh to intersect.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane to intersect with.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Polyline">Polyline</a>[]<br />An array of polylines describing the intersection loops or null (Nothing in Visual Basic) if no intersections could be found.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="Overload_Rhino_Geometry_Intersect_Intersection_MeshPlane">MeshPlane Overload</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />