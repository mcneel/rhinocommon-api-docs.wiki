# FileSettings.FindFile Method 
 

Searches for a file using Rhino's search imagePath. Rhino will look for a file in the following locations: 1. The current document's folder. 2. Folder's specified in Options dialog, File tab. 3. Rhino's System folders.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static string FindFile(
	string fileName
)
```

**VB**<br />
``` VB
Public Shared Function FindFile ( 
	fileName As String
) As String
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />short file name to search for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />full imagePath on success; null on error.

## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_FileSettings">FileSettings Class</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />