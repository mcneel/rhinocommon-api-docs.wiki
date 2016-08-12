# BoundingBox.Union Method (BoundingBox)
 

Updates this BoundingBox to represent the union of itself and another box.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Union(
	BoundingBox other
)
```

**VB**<br />
``` VB
Public Sub Union ( 
	other As BoundingBox
)
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Box to include in this union.</dd></dl>

## Remarks
If either this BoundingBox or the other BoundingBox is InValid, the Valid BoundingBox will be the only one included in the union.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Union">Union Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />