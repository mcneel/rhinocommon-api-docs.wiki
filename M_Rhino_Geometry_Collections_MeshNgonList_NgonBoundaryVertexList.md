# MeshNgonList.NgonBoundaryVertexList Method 
 

Get an ngon's boundary points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d[] NgonBoundaryVertexList(
	MeshNgon ngon,
	bool bAppendStartPoint
)
```

**VB**<br />
``` VB
Public Function NgonBoundaryVertexList ( 
	ngon As MeshNgon,
	bAppendStartPoint As Boolean
) As Point3d()
```


#### Parameters
&nbsp;<dl><dt>ngon</dt><dd>Type: <a href="T_Rhino_Geometry_MeshNgon">Rhino.Geometry.MeshNgon</a><br />ngon.</dd><dt>bAppendStartPoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the first point in the list is also appended to the end of the list to create a closed polyline.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>[]<br />A list of ngon boundary points.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshNgonList">MeshNgonList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />