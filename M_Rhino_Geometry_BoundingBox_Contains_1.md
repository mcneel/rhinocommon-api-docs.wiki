# BoundingBox.Contains Method (BoundingBox, Boolean)
 

Determines whether this boundingbox contains another boundingbox. 
The user can choose how to treat boundingboxes with coincidents surfaces.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Contains(
	BoundingBox box,
	bool strict
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	box As BoundingBox,
	strict As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Box to test.</dd><dt>strict</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the box needs to be fully on the inside of the boundingbox. I.e. coincident boxes will be considered 'outside'.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the box is (strictly) on the inside of this BoundingBox.

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Contains">Contains Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />