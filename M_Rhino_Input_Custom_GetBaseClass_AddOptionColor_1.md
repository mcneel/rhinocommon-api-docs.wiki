# GetBaseClass.AddOptionColor Method (LocalizeStringPair, OptionColor, String)
 

Add a command line option to get colors and automatically save the value.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AddOptionColor(
	LocalizeStringPair optionName,
	ref OptionColor colorValue,
	string prompt
)
```

**VB**<br />
``` VB
Public Function AddOptionColor ( 
	optionName As LocalizeStringPair,
	ByRef colorValue As OptionColor,
	prompt As String
) As Integer
```


#### Parameters
&nbsp;<dl><dt>optionName</dt><dd>Type: <a href="T_Rhino_UI_LocalizeStringPair">Rhino.UI.LocalizeStringPair</a><br />option description.</dd><dt>colorValue</dt><dd>Type: <a href="T_Rhino_Input_Custom_OptionColor">Rhino.Input.Custom.OptionColor</a><br />The current color value.</dd><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />option prompt shown if the user selects this option</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />option index value (>0) or 0 if option cannot be added.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="Overload_Rhino_Input_Custom_GetBaseClass_AddOptionColor">AddOptionColor Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />