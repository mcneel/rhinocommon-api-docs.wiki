# Localization.FormatNumber Method 
 

Get a string version of a number in a given unit system / display mode.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static string FormatNumber(
	double x,
	UnitSystem units,
	DistanceDisplayMode mode,
	int precision,
	bool appendUnitSystemName
)
```

**VB**<br />
``` VB
Public Shared Function FormatNumber ( 
	x As Double,
	units As UnitSystem,
	mode As DistanceDisplayMode,
	precision As Integer,
	appendUnitSystemName As Boolean
) As String
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The number to format into a string.</dd><dt>units</dt><dd>Type: <a href="T_Rhino_UnitSystem">Rhino.UnitSystem</a><br />The unit system for the number.</dd><dt>mode</dt><dd>Type: <a href="T_Rhino_UI_DistanceDisplayMode">Rhino.UI.DistanceDisplayMode</a><br />How the number should be formatted.</dd><dt>precision</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The precision of the number.</dd><dt>appendUnitSystemName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Adds unit system name to the end of the number.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The formatted number.

## See Also


#### Reference
<a href="T_Rhino_UI_Localization">Localization Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />