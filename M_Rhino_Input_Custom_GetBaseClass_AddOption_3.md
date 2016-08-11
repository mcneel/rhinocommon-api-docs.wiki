# GetBaseClass.AddOption Method (String, String)
 

Adds a command line option.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AddOption(
	string englishOption,
	string englishOptionValue
)
```

**VB**<br />
``` VB
Public Function AddOption ( 
	englishOption As String,
	englishOptionValue As String
) As Integer
```


#### Parameters
&nbsp;<dl><dt>englishOption</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Must only consist of letters and numbers (no characters list periods, spaces, or dashes)</dd><dt>englishOptionValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The option value in English, visualized after an equality sign.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Option index value (>0) or 0 if option cannot be added.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="Overload_Rhino_Input_Custom_GetBaseClass_AddOption">AddOption Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />