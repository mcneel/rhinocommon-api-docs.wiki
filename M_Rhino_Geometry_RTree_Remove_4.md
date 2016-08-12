# RTree.Remove Method (Point3d, IntPtr)
 

Removes an element from the tree.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Remove(
	Point3d point,
	IntPtr elementId
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	point As Point3d,
	elementId As IntPtr
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point.</dd><dt>elementId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if element was successfully removed.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTree">RTree Class</a><br /><a href="Overload_Rhino_Geometry_RTree_Remove">Remove Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />