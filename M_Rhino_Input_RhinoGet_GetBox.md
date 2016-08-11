# RhinoGet.GetBox Method (Box)
 

Asks the user to select a Box in the viewport.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result GetBox(
	out Box box
)
```

**VB**<br />
``` VB
Public Shared Function GetBox ( 
	<OutAttribute> ByRef box As Box
) As Result
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_Box">Rhino.Geometry.Box</a><br />If the result is Success, this parameter will be filled out.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />Commands.Result.Success if successful.

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="Overload_Rhino_Input_RhinoGet_GetBox">GetBox Overload</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />