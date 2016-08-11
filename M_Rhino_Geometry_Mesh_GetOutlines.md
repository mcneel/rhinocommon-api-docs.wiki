# Mesh.GetOutlines Method (RhinoViewport)
 

Constructs the outlines of a mesh. The projection information in the viewport is used to determine how the outlines are projected.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Polyline[] GetOutlines(
	RhinoViewport viewport
)
```

**VB**<br />
``` VB
Public Function GetOutlines ( 
	viewport As RhinoViewport
) As Polyline()
```


#### Parameters
&nbsp;<dl><dt>viewport</dt><dd>Type: <a href="T_Rhino_Display_RhinoViewport">Rhino.Display.RhinoViewport</a><br />A viewport to determine projection direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Polyline">Polyline</a>[]<br />An array of polylines, or null on error.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_GetOutlines">GetOutlines Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />