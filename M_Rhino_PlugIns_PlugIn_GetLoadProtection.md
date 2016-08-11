# PlugIn.GetLoadProtection Method 
 

Get load protection state for a plug-in

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool GetLoadProtection(
	Guid pluginId,
	out bool loadSilently
)
```

**VB**<br />
``` VB
Public Shared Function GetLoadProtection ( 
	pluginId As Guid,
	<OutAttribute> ByRef loadSilently As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>pluginId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />\[Missing <param name="pluginId"/> documentation for "M:Rhino.PlugIns.PlugIn.GetLoadProtection(System.Guid,System.Boolean@)"\]</dd><dt>loadSilently</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="loadSilently"/> documentation for "M:Rhino.PlugIns.PlugIn.GetLoadProtection(System.Guid,System.Boolean@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.PlugIns.PlugIn.GetLoadProtection(System.Guid,System.Boolean@)"\]

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />