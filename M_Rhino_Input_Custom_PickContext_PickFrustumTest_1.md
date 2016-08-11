# PickContext.PickFrustumTest Method (BoundingBox, Boolean)
 

Fast test to check if a bounding box intersects a pick frustum.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool PickFrustumTest(
	BoundingBox box,
	out bool boxCompletelyInFrustum
)
```

**VB**<br />
``` VB
Public Function PickFrustumTest ( 
	box As BoundingBox,
	<OutAttribute> ByRef boxCompletelyInFrustum As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />\[Missing <param name="box"/> documentation for "M:Rhino.Input.Custom.PickContext.PickFrustumTest(Rhino.Geometry.BoundingBox,System.Boolean@)"\]</dd><dt>boxCompletelyInFrustum</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to true if the box is completely contained in the pick frustum. When doing a window or crossing pick, you can immediately return a hit if the object's bounding box is completely inside of the pick frustum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />False if bbox is invalid or box does not intersect the pick frustum

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_PickContext">PickContext Class</a><br /><a href="Overload_Rhino_Input_Custom_PickContext_PickFrustumTest">PickFrustumTest Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />