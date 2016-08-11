# FileSettings.GetDataFolder Method 
 

Gets the data folder for machine or current user.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static string GetDataFolder(
	bool currentUser
)
```

**VB**<br />
``` VB
Public Shared Function GetDataFolder ( 
	currentUser As Boolean
) As String
```


#### Parameters
&nbsp;<dl><dt>currentUser</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the query relates to the current user.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A directory to user or machine data.

## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_FileSettings">FileSettings Class</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />