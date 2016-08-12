# Mesh.CreateFromClosedPolyline Method 
 

Attempts to create a Mesh that is a triangulation of a closed polyline.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateFromClosedPolyline(
	Polyline polyline
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromClosedPolyline ( 
	polyline As Polyline
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>polyline</dt><dd>Type: <a href="T_Rhino_Geometry_Polyline">Rhino.Geometry.Polyline</a><br />must be closed</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />New mesh on success or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />