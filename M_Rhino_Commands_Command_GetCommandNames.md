# Command.GetCommandNames Method 
 

Gets list of command names in Rhino. This list does not include Test, Alpha, or System commands.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static string[] GetCommandNames(
	bool english,
	bool loaded
)
```

**VB**<br />
``` VB
Public Shared Function GetCommandNames ( 
	english As Boolean,
	loaded As Boolean
) As String()
```


#### Parameters
&nbsp;<dl><dt>english</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, retrieve the english name for every command. if false, retrieve the local name for every command.</dd><dt>loaded</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, only get names of currently loaded commands. if false, get names of all registered (may not be currently loaded) commands.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />An array instance with command names. This array could be empty, but not null.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_Command">Command Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />