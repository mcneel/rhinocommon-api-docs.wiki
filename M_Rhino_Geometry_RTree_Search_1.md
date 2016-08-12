# RTree.Search Method (BoundingBox, EventHandler(RTreeEventArgs), Object)
 

Searches for items in a bounding box. 
The bounding box can be singular and contain exactly one single point.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Search(
	BoundingBox box,
	EventHandler<RTreeEventArgs> callback,
	Object tag
)
```

**VB**<br />
``` VB
Public Function Search ( 
	box As BoundingBox,
	callback As EventHandler(Of RTreeEventArgs),
	tag As Object
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />A bounding box.</dd><dt>callback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Rhino_Geometry_RTreeEventArgs">RTreeEventArgs</a>)<br />An event handler to be raised when items are found.</dd><dt>tag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />State to be passed inside the <a href="T_Rhino_Geometry_RTreeEventArgs">RTreeEventArgs</a> Tag property.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if entire tree was searched. It is possible no results were found.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTree">RTree Class</a><br /><a href="Overload_Rhino_Geometry_RTree_Search">Search Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />