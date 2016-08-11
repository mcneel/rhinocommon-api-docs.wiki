# GetBaseClass.AddOptionDouble Method (String, OptionDouble, String)
 

Adds a command line option to get numbers and automatically save the value.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AddOptionDouble(
	string englishName,
	ref OptionDouble numberValue,
	string prompt
)
```

**VB**<br />
``` VB
Public Function AddOptionDouble ( 
	englishName As String,
	ByRef numberValue As OptionDouble,
	prompt As String
) As Integer
```


#### Parameters
&nbsp;<dl><dt>englishName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Must only consist of letters and numbers (no characters list periods, spaces, or dashes)</dd><dt>numberValue</dt><dd>Type: <a href="T_Rhino_Input_Custom_OptionDouble">Rhino.Input.Custom.OptionDouble</a><br />Current value.</dd><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />option prompt shown if the user selects this option. If null or empty, then the option name is used as the get number prompt.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />option index value (>0) or 0 if option cannot be added.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="Overload_Rhino_Input_Custom_GetBaseClass_AddOptionDouble">AddOptionDouble Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />