# VisualAnalysisMode.DrawCurveObject Method 
 

If Style==Wireframe, then the default decomposes the curve object into nurbs curve segments and calls the virtual DrawNurbsCurve for each segment.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void DrawCurveObject(
	CurveObject curve,
	DisplayPipeline pipeline
)
```

**VB**<br />
``` VB
Protected Overridable Sub DrawCurveObject ( 
	curve As CurveObject,
	pipeline As DisplayPipeline
)
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_DocObjects_CurveObject">Rhino.DocObjects.CurveObject</a><br />A document curve object.</dd><dt>pipeline</dt><dd>Type: <a href="T_Rhino_Display_DisplayPipeline">Rhino.Display.DisplayPipeline</a><br />The drawing pipeline.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />