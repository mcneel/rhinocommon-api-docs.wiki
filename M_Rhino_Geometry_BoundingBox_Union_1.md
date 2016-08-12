# BoundingBox.Union Method (BoundingBox, BoundingBox)
 

Returns a new BoundingBox that represents the union of boxes a and b.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static BoundingBox Union(
	BoundingBox a,
	BoundingBox b
)
```

**VB**<br />
``` VB
Public Shared Function Union ( 
	a As BoundingBox,
	b As BoundingBox
) As BoundingBox
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />First box to include in union.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Second box to include in union.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a><br />The BoundingBox that contains both a and b.

## Remarks
Invalid boxes are ignored and will not affect the union.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Union">Union Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />