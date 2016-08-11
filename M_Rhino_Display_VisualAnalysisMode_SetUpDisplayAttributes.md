# VisualAnalysisMode.SetUpDisplayAttributes Method 
 

If an analysis mode needs to modify display attributes, this is the place to do it. In particular, Style==Texture, then this function must be overridden.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void SetUpDisplayAttributes(
	RhinoObject obj,
	DisplayPipelineAttributes attributes
)
```

**VB**<br />
``` VB
Protected Overridable Sub SetUpDisplayAttributes ( 
	obj As RhinoObject,
	attributes As DisplayPipelineAttributes
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />The object for which to set up attributes.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_Display_DisplayPipelineAttributes">Rhino.Display.DisplayPipelineAttributes</a><br />The linked attributes.</dd></dl>

## Remarks
Shaded analysis modes that use texture mapping, like zebra and emap, override this function set the tex, diffuse_color, and EnableLighting parameter.

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />