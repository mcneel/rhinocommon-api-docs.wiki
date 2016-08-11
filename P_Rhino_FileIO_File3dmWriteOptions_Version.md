# File3dmWriteOptions.Version Property 
 


File version. Default is major version number of this assembly version.

Must be in range [2; current version].

Alternatively, 0 is a placeholder for the last valid version.

Rhino can read its current version, plus earlier file versions except 1.

Use latest version when possible.


**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Version { get; set; }
```

**VB**<br />
``` VB
Public Property Version As Integer
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmWriteOptions">File3dmWriteOptions Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />