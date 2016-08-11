# HostUtils.CreatePlugIn Method 
 

Instantiates a plug-in type and registers the associated commands and classes.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static PlugIn CreatePlugIn(
	Type pluginType,
	bool printDebugMessages
)
```

**VB**<br />
``` VB
Public Shared Function CreatePlugIn ( 
	pluginType As Type,
	printDebugMessages As Boolean
) As PlugIn
```


#### Parameters
&nbsp;<dl><dt>pluginType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />A plug-in type. This type must derive from <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a>.</dd><dt>printDebugMessages</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if debug messages should be printed.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a><br />A new plug-in instance.

## See Also


#### Reference
<a href="T_Rhino_Runtime_HostUtils">HostUtils Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />