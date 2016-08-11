# RenderPlugIn.OnSetCurrent Method 
 

This plug-in (has become)/(is no longer) the current render plug-in

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void OnSetCurrent(
	bool current
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnSetCurrent ( 
	current As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>current</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true then this plug-in is now the current render plug-in otherwise it is no longer the current render plug-in.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_RenderPlugIn">RenderPlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />