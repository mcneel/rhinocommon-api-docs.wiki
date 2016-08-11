# Localization.UnitSystemName Method 
 

Gets localized unit system name. Uses current application locale id.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static string UnitSystemName(
	UnitSystem units,
	bool capitalize,
	bool singular,
	bool abbreviate
)
```

**VB**<br />
``` VB
Public Shared Function UnitSystemName ( 
	units As UnitSystem,
	capitalize As Boolean,
	singular As Boolean,
	abbreviate As Boolean
) As String
```


#### Parameters
&nbsp;<dl><dt>units</dt><dd>Type: <a href="T_Rhino_UnitSystem">Rhino.UnitSystem</a><br />The unit system.</dd><dt>capitalize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the name should be capitalized.</dd><dt>singular</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the name is expressed for a singular element.</dd><dt>abbreviate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if name should be the abbreviation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The unit system name.

## See Also


#### Reference
<a href="T_Rhino_UI_Localization">Localization Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />