# FileSettings.AddSearchPath Method 
 

Adds a new imagePath to Rhino's search imagePath list. See "Options Files settings" in the Rhino help file for more details.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static int AddSearchPath(
	string folder,
	int index
)
```

**VB**<br />
``` VB
Public Shared Function AddSearchPath ( 
	folder As String,
	index As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>folder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />[in] The valid folder, or imagePath, to add.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />[in] A zero-based position index in the search imagePath list to insert the string. If -1, the imagePath will be appended to the end of the list.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index where the item was inserted if success. 
-1 on failure.


## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_FileSettings">FileSettings Class</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />