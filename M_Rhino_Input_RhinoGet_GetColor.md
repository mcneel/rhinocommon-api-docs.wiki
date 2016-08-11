# RhinoGet.GetColor Method 
 

Easy to use color getter.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result GetColor(
	string prompt,
	bool acceptNothing,
	ref Color color
)
```

**VB**<br />
``` VB
Public Shared Function GetColor ( 
	prompt As String,
	acceptNothing As Boolean,
	ByRef color As Color
) As Result
```


#### Parameters
&nbsp;<dl><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command prompt.</dd><dt>acceptNothing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the user can press enter.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color value returned here. also used as default color.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />
Commands.Result.Success - got color.

Commands.Result.Nothing - user pressed enter.

Commands.Result.Cancel - user cancel color getting.


## Remarks
If you need options or more advanced user interface, then use GetColor class.

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />