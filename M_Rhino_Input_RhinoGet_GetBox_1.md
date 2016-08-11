# RhinoGet.GetBox Method (Box, GetBoxMode, Point3d, String, String, String)
 

Asks the user to select a Box in the viewport.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result GetBox(
	out Box box,
	GetBoxMode mode,
	Point3d basePoint,
	string prompt1,
	string prompt2,
	string prompt3
)
```

**VB**<br />
``` VB
Public Shared Function GetBox ( 
	<OutAttribute> ByRef box As Box,
	mode As GetBoxMode,
	basePoint As Point3d,
	prompt1 As String,
	prompt2 As String,
	prompt3 As String
) As Result
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_Box">Rhino.Geometry.Box</a><br />If the result is Success, this parameter will be filled out.</dd><dt>mode</dt><dd>Type: <a href="T_Rhino_Input_GetBoxMode">Rhino.Input.GetBoxMode</a><br />A particular "get box" mode, or <a href="T_Rhino_Input_GetBoxMode">All</a>.</dd><dt>basePoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Optional base point. Supply Point3d.Unset if you don't want to use this.</dd><dt>prompt1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Optional first prompt. Supply null to use the default prompt.</dd><dt>prompt2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Optional second prompt. Supply null to use the default prompt.</dd><dt>prompt3</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Optional third prompt. Supply null to use the default prompt.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />Commands.Result.Success if successful.

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="Overload_Rhino_Input_RhinoGet_GetBox">GetBox Overload</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />