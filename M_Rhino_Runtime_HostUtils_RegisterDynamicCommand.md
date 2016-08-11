# HostUtils.RegisterDynamicCommand Method 
 

Adds a new dynamic command to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool RegisterDynamicCommand(
	PlugIn plugin,
	Command cmd
)
```

**VB**<br />
``` VB
Public Shared Function RegisterDynamicCommand ( 
	plugin As PlugIn,
	cmd As Command
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>plugin</dt><dd>Type: <a href="T_Rhino_PlugIns_PlugIn">Rhino.PlugIns.PlugIn</a><br />Plugin that owns the command.</dd><dt>cmd</dt><dd>Type: <a href="T_Rhino_Commands_Command">Rhino.Commands.Command</a><br />Command to add.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## See Also


#### Reference
<a href="T_Rhino_Runtime_HostUtils">HostUtils Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />