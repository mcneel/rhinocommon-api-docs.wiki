# BinaryArchiveReader.Read3dmChunkVersion Method 
 

A chunk version is a single byte that encodes a major.minor version number. Useful when creating I/O code for 3dm chunks that may change in the future. Increment the minor version number if new information is added to the end of the chunk. Increment the major version if the format of the chunk changes in some other way.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Read3dmChunkVersion(
	out int major,
	out int minor
)
```

**VB**<br />
``` VB
Public Sub Read3dmChunkVersion ( 
	<OutAttribute> ByRef major As Integer,
	<OutAttribute> ByRef minor As Integer
)
```


#### Parameters
&nbsp;<dl><dt>major</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 to 15.</dd><dt>minor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 to 16.</dd></dl>

#### Return Value
Type: <br />true on successful read.

## See Also


#### Reference
<a href="T_Rhino_FileIO_BinaryArchiveReader">BinaryArchiveReader Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />