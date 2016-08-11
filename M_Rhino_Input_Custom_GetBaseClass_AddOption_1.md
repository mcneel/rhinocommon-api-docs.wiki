# GetBaseClass.AddOption Method (LocalizeStringPair, LocalizeStringPair)
 

Adds a command line option.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AddOption(
	LocalizeStringPair optionName,
	LocalizeStringPair optionValue
)
```

**VB**<br />
``` VB
Public Function AddOption ( 
	optionName As LocalizeStringPair,
	optionValue As LocalizeStringPair
) As Integer
```


#### Parameters
&nbsp;<dl><dt>optionName</dt><dd>Type: <a href="T_Rhino_UI_LocalizeStringPair">Rhino.UI.LocalizeStringPair</a><br />Must only consist of letters and numbers (no characters list periods, spaces, or dashes)</dd><dt>optionValue</dt><dd>Type: <a href="T_Rhino_UI_LocalizeStringPair">Rhino.UI.LocalizeStringPair</a><br />The localized value visualized after an equality sign.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />option index value (>0) or 0 if option cannot be added.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="Overload_Rhino_Input_Custom_GetBaseClass_AddOption">AddOption Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />