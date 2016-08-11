# File3dm.Write Method (String, Int32)
 

Writes contents of this model to an openNURBS archive. If the model is not valid, then Write will refuse to write it.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Write(
	string path,
	int version
)
```

**VB**<br />
``` VB
Public Function Write ( 
	path As String,
	version As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file name to use for writing.</dd><dt>version</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Version of the openNURBS archive to write. Must be [2; current version]. Rhino can read its current version, plus earlier file versions except 1. Use latest version when possible. 
Alternatively, 0 is a placeholder for the last valid version.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if archive is written with no error. false if errors occur.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dm">File3dm Class</a><br /><a href="Overload_Rhino_FileIO_File3dm_Write">Write Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />