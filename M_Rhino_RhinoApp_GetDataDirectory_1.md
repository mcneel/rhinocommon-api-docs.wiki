# RhinoApp.GetDataDirectory Method (Boolean, Boolean, String)
 

Gets the data directory.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static string GetDataDirectory(
	bool localUser,
	bool forceDirectoryCreation,
	string subDirectory
)
```

**VB**<br />
``` VB
Public Shared Function GetDataDirectory ( 
	localUser As Boolean,
	forceDirectoryCreation As Boolean,
	subDirectory As String
) As String
```


#### Parameters
&nbsp;<dl><dt>localUser</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` local user.</dd><dt>forceDirectoryCreation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` force directory creation.</dd><dt>subDirectory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Sub directory, will get appended to the end of the data directory. if forceDirectoryCreation is true then this directory will get created and writable.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The data directory.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoApp">RhinoApp Class</a><br /><a href="Overload_Rhino_RhinoApp_GetDataDirectory">GetDataDirectory Overload</a><br /><a href="N_Rhino">Rhino Namespace</a><br />