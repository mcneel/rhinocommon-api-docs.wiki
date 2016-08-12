# RTree.SearchOverlaps Method 
 

Searches two R-trees for all pairs elements whose bounding boxes overlap.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool SearchOverlaps(
	RTree treeA,
	RTree treeB,
	double tolerance,
	EventHandler<RTreeEventArgs> callback
)
```

**VB**<br />
``` VB
Public Shared Function SearchOverlaps ( 
	treeA As RTree,
	treeB As RTree,
	tolerance As Double,
	callback As EventHandler(Of RTreeEventArgs)
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>treeA</dt><dd>Type: <a href="T_Rhino_Geometry_RTree">Rhino.Geometry.RTree</a><br />A first tree.</dd><dt>treeB</dt><dd>Type: <a href="T_Rhino_Geometry_RTree">Rhino.Geometry.RTree</a><br />A second tree.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If the distance between a pair of bounding boxes is less than tolerance, then callback is called.</dd><dt>callback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Rhino_Geometry_RTreeEventArgs">RTreeEventArgs</a>)<br />A callback event handler.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if entire tree was searched. It is possible no results were found.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTree">RTree Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />