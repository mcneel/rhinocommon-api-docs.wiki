# LOC.COV Method (String, Object)
 

Command option name strings that need to be localized should call this function. The COV function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.COV. The function is then replaced with a call to Localization.LocalizeCommandOptionValue using a unique context ID.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static LocalizeStringPair COV(
	string engilsh,
	Object assemblyFromObject
)
```

**VB**<br />
``` VB
Public Shared Function COV ( 
	engilsh As String,
	assemblyFromObject As Object
) As LocalizeStringPair
```


#### Parameters
&nbsp;<dl><dt>engilsh</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] The English string to localize.</dd><dt>assemblyFromObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />[in] The object that identifies the assembly that owns the command option value.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_UI_LocalizeStringPair">LocalizeStringPair</a><br />Returns localized string pair with both the English and local names set to the English value.

## See Also


#### Reference
<a href="T_Rhino_UI_LOC">LOC Class</a><br /><a href="Overload_Rhino_UI_LOC_COV">COV Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />