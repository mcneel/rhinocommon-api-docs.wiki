# CommandLineOption.IsValidOptionValueName Method 
 

Test a string to see if it can be used as an option value in RhinoGet::AddCommandOption, RhinoGet::AddCommandOptionToggle, or RhinoGet::AddCommandOptionList.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool IsValidOptionValueName(
	string optionValue
)
```

**VB**<br />
``` VB
Public Shared Function IsValidOptionValueName ( 
	optionValue As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>optionValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string to be tested.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if string can be used as an option value.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_CommandLineOption">CommandLineOption Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />