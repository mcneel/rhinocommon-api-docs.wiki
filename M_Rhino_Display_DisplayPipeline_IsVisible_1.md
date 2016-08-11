# DisplayPipeline.IsVisible Method (BoundingBox)
 

Test a given box for visibility inside the view frustum under the current viewport and model transformation settings.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsVisible(
	BoundingBox bbox
)
```

**VB**<br />
``` VB
Public Function IsVisible ( 
	bbox As BoundingBox
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>bbox</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Box to test for visibility.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if at least some portion of the box is visible, false if not.

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_IsVisible">IsVisible Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />