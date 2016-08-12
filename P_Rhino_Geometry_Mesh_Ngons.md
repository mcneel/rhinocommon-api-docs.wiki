# Mesh.Ngons Property 
 

Gets access to the mesh ngon list. 
Ngons represent groups of Faces (triangles + quads).

Faces are used to tessellate an Ngon internally.

When a triangle or quad is referenced in the Ngon list, it is no longer visualized and conceived as a single entity, but takes part of the Ngon.

If you need to get access to both Ngons and the faces that are not referenced by Ngons, that is, all polygons that are visible in the mesh, then use the <a href="M_Rhino_Geometry_Mesh_GetNgonAndFacesEnumerable">GetNgonAndFacesEnumerable()</a> helper method.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public MeshNgonList Ngons { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Ngons As MeshNgonList
	Get
```


#### Property Value
Type: <a href="T_Rhino_Geometry_Collections_MeshNgonList">MeshNgonList</a>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />