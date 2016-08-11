# VisualAnalysisMode.DrawNurbsSurface Method 
 

Draws a NURBS surface. This is a good function to override to display object-related meshes. 
The default implementation does nothing.


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void DrawNurbsSurface(
	RhinoObject obj,
	NurbsSurface surface,
	DisplayPipeline pipeline
)
```

**VB**<br />
``` VB
Protected Overridable Sub DrawNurbsSurface ( 
	obj As RhinoObject,
	surface As NurbsSurface,
	pipeline As DisplayPipeline
)
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />A Rhino object corresponding to the surface.</dd><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_NurbsSurface">Rhino.Geometry.NurbsSurface</a><br />The surface geometry.</dd><dt>pipeline</dt><dd>Type: <a href="T_Rhino_Display_DisplayPipeline">Rhino.Display.DisplayPipeline</a><br />The current display pipeline.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />