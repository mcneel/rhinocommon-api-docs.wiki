# BinaryArchiveWriter.BeginWrite3dmChunk Method (UInt32, Int32, Int32)
 

Begins writing a chunk

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool BeginWrite3dmChunk(
	uint typecode,
	int majorVersion,
	int minorVersion
)
```

**VB**<br />
``` VB
Public Function BeginWrite3dmChunk ( 
	typecode As UInteger,
	majorVersion As Integer,
	minorVersion As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>typecode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />chunk's typecode</dd><dt>majorVersion</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="majorVersion"/> documentation for "M:Rhino.FileIO.BinaryArchiveWriter.BeginWrite3dmChunk(System.UInt32,System.Int32,System.Int32)"\]</dd><dt>minorVersion</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="minorVersion"/> documentation for "M:Rhino.FileIO.BinaryArchiveWriter.BeginWrite3dmChunk(System.UInt32,System.Int32,System.Int32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if input was valid and chunk was started. In this case you must call EndWrite3dmChunk(), even if something goes wrong while you attempt to write the contents of the chunk. False if input was not valid or the write failed.

## See Also


#### Reference
<a href="T_Rhino_FileIO_BinaryArchiveWriter">BinaryArchiveWriter Class</a><br /><a href="Overload_Rhino_FileIO_BinaryArchiveWriter_BeginWrite3dmChunk">BeginWrite3dmChunk Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />