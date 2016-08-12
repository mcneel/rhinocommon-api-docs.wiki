# Command.LookupCommandId Method 
 

Returns the ID of a command.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Guid LookupCommandId(
	string name,
	bool searchForEnglishName
)
```

**VB**<br />
``` VB
Public Shared Function LookupCommandId ( 
	name As String,
	searchForEnglishName As Boolean
) As Guid
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the command.</dd><dt>searchForEnglishName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the name is to searched in English. This ensures that a '_' is prepended to the name.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />An of the command, or <a href="http://msdn2.microsoft.com/en-us/library/tek32c92" target="_blank">Empty</a> on error.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_Command">Command Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />