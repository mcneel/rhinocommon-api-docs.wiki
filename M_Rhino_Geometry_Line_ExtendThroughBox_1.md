# Line.ExtendThroughBox Method (BoundingBox, Double)
 

Ensure the line extends all the way through a box. Note, this does not result in the shortest possible line that overlaps the box.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ExtendThroughBox(
	BoundingBox box,
	double additionalLength
)
```

**VB**<br />
``` VB
Public Function ExtendThroughBox ( 
	box As BoundingBox,
	additionalLength As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Box to extend through.</dd><dt>additionalLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Additional length to append at both sides of the line.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Line">Line Structure</a><br /><a href="Overload_Rhino_Geometry_Line_ExtendThroughBox">ExtendThroughBox Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />