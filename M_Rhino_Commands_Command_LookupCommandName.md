# Command.LookupCommandName Method 
 

Returns the command name given a command ID.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static string LookupCommandName(
	Guid commandId,
	bool englishName
)
```

**VB**<br />
``` VB
Public Shared Function LookupCommandName ( 
	commandId As Guid,
	englishName As Boolean
) As String
```


#### Parameters
&nbsp;<dl><dt>commandId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />A command ID.</dd><dt>englishName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the requested command is in English.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The command name, or null on error.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_Command">Command Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />