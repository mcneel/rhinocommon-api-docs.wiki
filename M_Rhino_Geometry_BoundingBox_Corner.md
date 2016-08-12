# BoundingBox.Corner Method 
 

Gets one of the eight corners of the box.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d Corner(
	bool minX,
	bool minY,
	bool minZ
)
```

**VB**<br />
``` VB
Public Function Corner ( 
	minX As Boolean,
	minY As Boolean,
	minZ As Boolean
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>minX</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true for the minimum on the X axis; false for the maximum.</dd><dt>minY</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true for the minimum on the Y axis; false for the maximum.</dd><dt>minZ</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true for the minimum on the Z axis; false for the maximum.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The requested point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />