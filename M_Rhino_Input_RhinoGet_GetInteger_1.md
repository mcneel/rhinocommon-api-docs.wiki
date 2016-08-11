# RhinoGet.GetInteger Method (String, Boolean, Int32, Int32, Int32)
 

Easy to use number getter.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result GetInteger(
	string prompt,
	bool acceptNothing,
	ref int outputNumber,
	int lowerLimit,
	int upperLimit
)
```

**VB**<br />
``` VB
Public Shared Function GetInteger ( 
	prompt As String,
	acceptNothing As Boolean,
	ByRef outputNumber As Integer,
	lowerLimit As Integer,
	upperLimit As Integer
) As Result
```


#### Parameters
&nbsp;<dl><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The command prompt.</dd><dt>acceptNothing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the user can press enter.</dd><dt>outputNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />default number is set to this value and number value returned here.</dd><dt>lowerLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The minimum allowed value.</dd><dt>upperLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum allowed value.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />Commands.Result.Success - got number Commands.Result.Nothing - user pressed enter Commands.Result.Cancel - user cancel number getting.

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="Overload_Rhino_Input_RhinoGet_GetInteger">GetInteger Overload</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />