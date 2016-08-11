# BinaryArchiveReader.EndRead3dmChunk Method 
 

Calling this will skip rest of stuff in chunk if it was only partially read.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool EndRead3dmChunk(
	bool suppressPartiallyReadChunkWarning
)
```

**VB**<br />
``` VB
Public Function EndRead3dmChunk ( 
	suppressPartiallyReadChunkWarning As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>suppressPartiallyReadChunkWarning</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Generally, a call to ON_WARNING is made when a chunk is partially read. If suppressPartiallyReadChunkWarning is true, then no warning is issued for partially read chunks.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.FileIO.BinaryArchiveReader.EndRead3dmChunk(System.Boolean)"\]

## See Also


#### Reference
<a href="T_Rhino_FileIO_BinaryArchiveReader">BinaryArchiveReader Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />