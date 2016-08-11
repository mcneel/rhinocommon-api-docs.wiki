# CommandAliasList.SetMacro Method 
 

Modifies the macro of a command alias.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool SetMacro(
	string alias,
	string macro
)
```

**VB**<br />
``` VB
Public Shared Function SetMacro ( 
	alias As String,
	macro As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>alias</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] The name of the command alias.</dd><dt>macro</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] The new command macro to run when the alias is executed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_CommandAliasList">CommandAliasList Class</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />