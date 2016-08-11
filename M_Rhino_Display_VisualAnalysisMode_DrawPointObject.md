# VisualAnalysisMode.DrawPointObject Method 
 

Draws one point. Override this method to add your custom behavior. 
The default implementation does nothing.


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void DrawPointObject(
	PointObject point,
	DisplayPipeline pipeline
)
```

**VB**<br />
``` VB
Protected Overridable Sub DrawPointObject ( 
	point As PointObject,
	pipeline As DisplayPipeline
)
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_DocObjects_PointObject">Rhino.DocObjects.PointObject</a><br />A point object.</dd><dt>pipeline</dt><dd>Type: <a href="T_Rhino_Display_DisplayPipeline">Rhino.Display.DisplayPipeline</a><br />The current display pipeline.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />