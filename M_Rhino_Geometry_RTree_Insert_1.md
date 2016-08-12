# RTree.Insert Method (BoundingBox, IntPtr)
 

Inserts an element into the tree.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Insert(
	BoundingBox box,
	IntPtr elementId
)
```

**VB**<br />
``` VB
Public Function Insert ( 
	box As BoundingBox,
	elementId As IntPtr
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />A bounding box.</dd><dt>elementId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if element was successfully inserted.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTree">RTree Class</a><br /><a href="Overload_Rhino_Geometry_RTree_Insert">Insert Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />