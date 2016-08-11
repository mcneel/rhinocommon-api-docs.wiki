# File3dm.WriteWithLog Method 
 

Writes contents of this model to an openNURBS archive. If the model is not valid, then Write will refuse to write it.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool WriteWithLog(
	string path,
	int version,
	out string errorLog
)
```

**VB**<br />
``` VB
Public Function WriteWithLog ( 
	path As String,
	version As Integer,
	<OutAttribute> ByRef errorLog As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file name to use for writing.</dd><dt>version</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Version of the openNURBS archive to write. Must be [2; current version]. Rhino can read its current version, plus earlier file versions except 1. Use latest version when possible. 
Alternatively, 0 is a placeholder for the last valid version.</dd><dt>errorLog</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />This argument will be filled by out reference.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if archive is written with no error. false if errors occur.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dm">File3dm Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />