# LOC.CON Method (String, Object)
 

Command option name strings that need to be localized should call this function. The CON function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.CON. The function is then replaced with a call to Localization.LocalizeCommandOptionName using a unique context ID.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static LocalizeStringPair CON(
	string english,
	Object assemblyFromObject
)
```

**VB**<br />
``` VB
Public Shared Function CON ( 
	english As String,
	assemblyFromObject As Object
) As LocalizeStringPair
```


#### Parameters
&nbsp;<dl><dt>english</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] The English string to localize.</dd><dt>assemblyFromObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />[in] The object that identifies the assembly that owns the command option name.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_UI_LocalizeStringPair">LocalizeStringPair</a><br />Returns localized string pair with both the English and local names set to the English value.

## See Also


#### Reference
<a href="T_Rhino_UI_LOC">LOC Class</a><br /><a href="Overload_Rhino_UI_LOC_CON">CON Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />