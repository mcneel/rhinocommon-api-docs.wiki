# RhinoApp.RunScript Method (String, String, Boolean)
 

Runs a Rhino command script.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool RunScript(
	string script,
	string mruDisplayString,
	bool echo
)
```

**VB**<br />
``` VB
Public Shared Function RunScript ( 
	script As String,
	mruDisplayString As String,
	echo As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>script</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] script to run.</dd><dt>mruDisplayString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] String to display in the most recent command list.</dd><dt>echo</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Controls how the script is echoed in the command output window. false = silent - nothing is echoed. true = verbatim - the script is echoed literally.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.RhinoApp.RunScript(System.String,System.String,System.Boolean)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ww58ded5" target="_blank">ApplicationException</a></td><td>If RunScript is being called while inside an event watcher.</td></tr></table>

## Remarks
Rhino acts as if each character in the script string had been typed in the command prompt. When RunScript is called from a "script runner" command, it completely runs the script before returning. When RunScript is called outside of a command, it returns and the script is run. This way menus and buttons can use RunScript to execute complicated functions.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoApp">RhinoApp Class</a><br /><a href="Overload_Rhino_RhinoApp_RunScript">RunScript Overload</a><br /><a href="N_Rhino">Rhino Namespace</a><br />