# RenderPlugIn.RenderWindow Method 
 

This function is obsolete and only exists for legacy purposes. Do not override this function - prefer overriding the version with the blowup parameter.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected abstract Result RenderWindow(
	RhinoDoc doc,
	RunMode modes,
	bool fastPreview,
	RhinoView view,
	Rectangle rect,
	bool inWindow
)
```

**VB**<br />
``` VB
Protected MustOverride Function RenderWindow ( 
	doc As RhinoDoc,
	modes As RunMode,
	fastPreview As Boolean,
	view As RhinoView,
	rect As Rectangle,
	inWindow As Boolean
) As Result
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_Rhino_RhinoDoc">Rhino.RhinoDoc</a><br />\[Missing <param name="doc"/> documentation for "M:Rhino.PlugIns.RenderPlugIn.RenderWindow(Rhino.RhinoDoc,Rhino.Commands.RunMode,System.Boolean,Rhino.Display.RhinoView,System.Drawing.Rectangle,System.Boolean)"\]</dd><dt>modes</dt><dd>Type: <a href="T_Rhino_Commands_RunMode">Rhino.Commands.RunMode</a><br />\[Missing <param name="modes"/> documentation for "M:Rhino.PlugIns.RenderPlugIn.RenderWindow(Rhino.RhinoDoc,Rhino.Commands.RunMode,System.Boolean,Rhino.Display.RhinoView,System.Drawing.Rectangle,System.Boolean)"\]</dd><dt>fastPreview</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="fastPreview"/> documentation for "M:Rhino.PlugIns.RenderPlugIn.RenderWindow(Rhino.RhinoDoc,Rhino.Commands.RunMode,System.Boolean,Rhino.Display.RhinoView,System.Drawing.Rectangle,System.Boolean)"\]</dd><dt>view</dt><dd>Type: <a href="T_Rhino_Display_RhinoView">Rhino.Display.RhinoView</a><br />\[Missing <param name="view"/> documentation for "M:Rhino.PlugIns.RenderPlugIn.RenderWindow(Rhino.RhinoDoc,Rhino.Commands.RunMode,System.Boolean,Rhino.Display.RhinoView,System.Drawing.Rectangle,System.Boolean)"\]</dd><dt>rect</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />\[Missing <param name="rect"/> documentation for "M:Rhino.PlugIns.RenderPlugIn.RenderWindow(Rhino.RhinoDoc,Rhino.Commands.RunMode,System.Boolean,Rhino.Display.RhinoView,System.Drawing.Rectangle,System.Boolean)"\]</dd><dt>inWindow</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="inWindow"/> documentation for "M:Rhino.PlugIns.RenderPlugIn.RenderWindow(Rhino.RhinoDoc,Rhino.Commands.RunMode,System.Boolean,Rhino.Display.RhinoView,System.Drawing.Rectangle,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />\[Missing <returns> documentation for "M:Rhino.PlugIns.RenderPlugIn.RenderWindow(Rhino.RhinoDoc,Rhino.Commands.RunMode,System.Boolean,Rhino.Display.RhinoView,System.Drawing.Rectangle,System.Boolean)"\]

## See Also


#### Reference
<a href="T_Rhino_PlugIns_RenderPlugIn">RenderPlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />