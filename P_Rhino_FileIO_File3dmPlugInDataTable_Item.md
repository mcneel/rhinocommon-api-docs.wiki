# File3dmPlugInDataTable.Item Property 
 

Gets the File3dmPlugInData at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public File3dmPlugInData this[
	int index
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	index As Integer
) As File3dmPlugInData
	Get
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of File3dmPlugInData to access.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_FileIO_File3dmPlugInData">File3dmPlugInData</a><br />The File3dmPlugInData at [index].

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">IndexOutOfRangeException</a></td><td>Thrown when the index is invalid.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmPlugInDataTable">File3dmPlugInDataTable Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />