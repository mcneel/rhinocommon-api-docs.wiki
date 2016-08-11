# DisplayPipeline.IsVisible Method (RhinoObject)
 

Test a given object for visibility inside the view frustum under the current viewport and model transformation settings. This function calls a virtual IsVisibleFinal function that subclassed pipelines can add extra tests to. In the base class, this test only tests visibility based on the objects world coordinates location and does not pay attention to the object's attributes. NOTE: Use CRhinoDisplayPipeline::IsVisible() to perform "visibility" tests based on location (is some part of the object in the view frustum). Use CRhinoDisplayPipeline::IsActive() to perform "visibility" tests based on object type.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsVisible(
	RhinoObject rhinoObject
)
```

**VB**<br />
``` VB
Public Function IsVisible ( 
	rhinoObject As RhinoObject
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>rhinoObject</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />Object to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the object is visible, false if not.

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_IsVisible">IsVisible Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />