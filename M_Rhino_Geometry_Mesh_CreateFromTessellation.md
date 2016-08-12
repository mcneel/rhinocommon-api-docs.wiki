# Mesh.CreateFromTessellation Method 
 

Attempts to create a mesh that is a triangulation of a list of points, projected on a plane, including its holes and fixed edges.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateFromTessellation(
	IEnumerable<Point3d> points,
	IEnumerable<IEnumerable<Point3d>> edges,
	Plane plane,
	bool allowNewVertices
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromTessellation ( 
	points As IEnumerable(Of Point3d),
	edges As IEnumerable(Of IEnumerable(Of Point3d)),
	plane As Plane,
	allowNewVertices As Boolean
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A list, an array or any enumerable of points.</dd><dt>edges</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>))<br />A list of polylines, or other lists of points representing edges. This can be null. If nested enumerable items are null, they will be discarded.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A plane.</dd><dt>allowNewVertices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the mesh might have more vertices than the list of input points, if doing so will improve long thin triangles.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new mesh, or null if not successful.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If points is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>If plane is not valid.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />