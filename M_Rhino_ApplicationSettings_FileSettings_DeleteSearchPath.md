# FileSettings.DeleteSearchPath Method 
 

Removes an existing imagePath from Rhino's search imagePath list. See "Options Files settings" in the Rhino help file for more details.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool DeleteSearchPath(
	string folder
)
```

**VB**<br />
``` VB
Public Shared Function DeleteSearchPath ( 
	folder As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>folder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] The valid folder, or imagePath, to remove.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true or false indicating success or failure.

## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_FileSettings">FileSettings Class</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />