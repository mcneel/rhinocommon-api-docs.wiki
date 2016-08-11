# File3dmObjectTable.FindByLayer Method 
 

Finds all File3dmObject that are in a given layer.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public File3dmObject[] FindByLayer(
	string layer
)
```

**VB**<br />
``` VB
Public Function FindByLayer ( 
	layer As String
) As File3dmObject()
```


#### Parameters
&nbsp;<dl><dt>layer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Layer to search.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_FileIO_File3dmObject">File3dmObject</a>[]<br />Array of objects that belong to the specified layer or empty array if no objects could be found.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />