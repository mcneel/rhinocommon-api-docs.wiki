# GetBaseClass.SetDefaultNumber Method 
 

Sets a number as default value that will be returned if the user presses ENTER key during the get.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void SetDefaultNumber(
	double defaultNumber
)
```

**VB**<br />
``` VB
Public Sub SetDefaultNumber ( 
	defaultNumber As Double
)
```


#### Parameters
&nbsp;<dl><dt>defaultNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />value for default number.</dd></dl>

## Remarks
Calling SetDefaultNumber will automatically handle setting the command prompt default and reacting to the user pressing ENTER. If the user presses ENTER to accept the default number, GetResult.Number is returned and RhinoGet.GotDefault() will return true. Calling SetDefaultNumber will clear any previous calls to SetDefaultString or SetDefaultPoint.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />