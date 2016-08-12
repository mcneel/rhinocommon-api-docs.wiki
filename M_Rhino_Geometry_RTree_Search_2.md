# RTree.Search Method (Sphere, EventHandler(RTreeEventArgs))
 

Searches for items in a sphere.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Search(
	Sphere sphere,
	EventHandler<RTreeEventArgs> callback
)
```

**VB**<br />
``` VB
Public Function Search ( 
	sphere As Sphere,
	callback As EventHandler(Of RTreeEventArgs)
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>sphere</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />bounds used for searching.</dd><dt>callback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Rhino_Geometry_RTreeEventArgs">RTreeEventArgs</a>)<br />An event handler to be raised when items are found.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if entire tree was searched. It is possible no results were found.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTree">RTree Class</a><br /><a href="Overload_Rhino_Geometry_RTree_Search">Search Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />