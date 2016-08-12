# RhinoDoc.Open Method 
 

Opens a 3dm file and makes it the active document. If called on windows the active document will be saved and closed and the new document will be opened and become the active document. If called on the Mac the file will be opened in a new document window.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static RhinoDoc Open(
	string filePath,
	out bool wasAlreadyOpen
)
```

**VB**<br />
``` VB
Public Shared Function Open ( 
	filePath As String,
	<OutAttribute> ByRef wasAlreadyOpen As Boolean
) As RhinoDoc
```


#### Parameters
&nbsp;<dl><dt>filePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Full path to the 3dm file to open</dd><dt>wasAlreadyOpen</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Will get set to true if there is a currently open document with the specified path; otherwise it will get set to false.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_RhinoDoc">RhinoDoc</a><br />Returns the newly opened document on success or null on error.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoDoc">RhinoDoc Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />