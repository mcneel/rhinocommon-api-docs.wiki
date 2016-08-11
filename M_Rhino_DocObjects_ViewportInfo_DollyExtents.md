# ViewportInfo.DollyExtents Method (BoundingBox, Double)
 

Dolly the camera location and so that the view frustum contains all of the document objects that can be seen in view. If the projection is perspective, the camera angle is not changed.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool DollyExtents(
	BoundingBox cameraCoordinateBoundingBox,
	double border
)
```

**VB**<br />
``` VB
Public Function DollyExtents ( 
	cameraCoordinateBoundingBox As BoundingBox,
	border As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>cameraCoordinateBoundingBox</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />\[Missing <param name="cameraCoordinateBoundingBox"/> documentation for "M:Rhino.DocObjects.ViewportInfo.DollyExtents(Rhino.Geometry.BoundingBox,System.Double)"\]</dd><dt>border</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If border > 1.0, then the fustum in enlarged by this factor to provide a border around the view. 1.1 works well for parallel projections; 0.0 is suggested for perspective projections.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if successful.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_DollyExtents">DollyExtents Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />