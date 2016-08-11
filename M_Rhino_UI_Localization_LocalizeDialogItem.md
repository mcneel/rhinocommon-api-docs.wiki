# Localization.LocalizeDialogItem Method 
 

Look in the dialog item list for the specified key and return the translated localized string if the key is found otherwise return the English string.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static string LocalizeDialogItem(
	Object assemblyOrObject,
	string key,
	string english
)
```

**VB**<br />
``` VB
Public Shared Function LocalizeDialogItem ( 
	assemblyOrObject As Object,
	key As String,
	english As String
) As String
```


#### Parameters
&nbsp;<dl><dt>assemblyOrObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An assembly or an object from an assembly.</dd><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="key"/> documentation for "M:Rhino.UI.Localization.LocalizeDialogItem(System.Object,System.String,System.String)"\]</dd><dt>english</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text in English.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Look in the dialog item list for the specified key and return the translated localized string if the key is found otherwise return the English string.

## See Also


#### Reference
<a href="T_Rhino_UI_Localization">Localization Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />