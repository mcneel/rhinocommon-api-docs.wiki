# RhinoApp.SendKeystrokes Method 
 

Sends a string of printable characters, including spaces, to Rhino's command line.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static void SendKeystrokes(
	string characters,
	bool appendReturn
)
```

**VB**<br />
``` VB
Public Shared Sub SendKeystrokes ( 
	characters As String,
	appendReturn As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>characters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] A string to characters to send to the command line. This can be null.</dd><dt>appendReturn</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />[in] Append a return character to the end of the string.</dd></dl>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoApp">RhinoApp Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />