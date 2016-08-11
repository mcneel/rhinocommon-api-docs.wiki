# LOC.COMMANDNAME Method 
 

Command names that need to be localized should call this function. The COMMANDNAME function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.COMMANDNAME and builds a record for each command name for the translators that can be used by developers in a commands overridden Rhino.Commands.Command.LocalName which should call Rhino.UI.Localization.LocalizeCommandName(EnglishName)

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static string COMMANDNAME(
	string english
)
```

**VB**<br />
``` VB
Public Shared Function COMMANDNAME ( 
	english As String
) As String
```


#### Parameters
&nbsp;<dl><dt>english</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] The English string to localize.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:Rhino.UI.LOC.COMMANDNAME(System.String)"\]

## See Also


#### Reference
<a href="T_Rhino_UI_LOC">LOC Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />