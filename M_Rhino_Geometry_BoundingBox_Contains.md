# BoundingBox.Contains Method (BoundingBox)
 

Determines whether this boundingbox contains another boundingbox. 
This is the same as calling Contains(box,false).


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Contains(
	BoundingBox box
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	box As BoundingBox
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Box to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the box is on the inside of this boundingbox, or is coincident with the surface of it.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Contains">Contains Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />