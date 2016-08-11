# RenderPlugIn.Render Method 
 

Called by Render and RenderPreview commands if this plug-in is set as the default render engine.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected abstract Result Render(
	RhinoDoc doc,
	RunMode mode,
	bool fastPreview
)
```

**VB**<br />
``` VB
Protected MustOverride Function Render ( 
	doc As RhinoDoc,
	mode As RunMode,
	fastPreview As Boolean
) As Result
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_Rhino_RhinoDoc">Rhino.RhinoDoc</a><br />A document.</dd><dt>mode</dt><dd>Type: <a href="T_Rhino_Commands_RunMode">Rhino.Commands.RunMode</a><br />A command running mode.</dd><dt>fastPreview</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, lower quality faster render expected.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />If true, then the renderer is required to construct a rapid preview and not the high-quality final result.

## See Also


#### Reference
<a href="T_Rhino_PlugIns_RenderPlugIn">RenderPlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />