# VisualAnalysisMode.DrawNurbsCurve Method 
 

Draws a NURBS curve. This is a good function to override for analysis modes like curvature hair display. 
The default implementation does nothing.


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void DrawNurbsCurve(
	RhinoObject obj,
	NurbsCurve curve,
	DisplayPipeline pipeline
)
```

**VB**<br />
``` VB
Protected Overridable Sub DrawNurbsCurve ( 
	obj As RhinoObject,
	curve As NurbsCurve,
	pipeline As DisplayPipeline
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />A Rhino object corresponding to the curve.</dd><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_NurbsCurve">Rhino.Geometry.NurbsCurve</a><br />The curve geometry.</dd><dt>pipeline</dt><dd>Type: <a href="T_Rhino_Display_DisplayPipeline">Rhino.Display.DisplayPipeline</a><br />The current display pipeline.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />