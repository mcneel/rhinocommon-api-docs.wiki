# BinaryArchiveReader.BeginRead3dmChunk Method (UInt32, Int32, Int32)
 

Begins reading a chunk that must be in the archive at this location.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool BeginRead3dmChunk(
	uint expectedTypeCode,
	out int majorVersion,
	out int minorVersion
)
```

**VB**<br />
``` VB
Public Function BeginRead3dmChunk ( 
	expectedTypeCode As UInteger,
	<OutAttribute> ByRef majorVersion As Integer,
	<OutAttribute> ByRef minorVersion As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>expectedTypeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="expectedTypeCode"/> documentation for "M:Rhino.FileIO.BinaryArchiveReader.BeginRead3dmChunk(System.UInt32,System.Int32@,System.Int32@)"\]</dd><dt>majorVersion</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="majorVersion"/> documentation for "M:Rhino.FileIO.BinaryArchiveReader.BeginRead3dmChunk(System.UInt32,System.Int32@,System.Int32@)"\]</dd><dt>minorVersion</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="minorVersion"/> documentation for "M:Rhino.FileIO.BinaryArchiveReader.BeginRead3dmChunk(System.UInt32,System.Int32@,System.Int32@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if beginning of the chunk was read. In this case you must call EndRead3dmChunk(), even if something goes wrong while you attempt to read the interior of the chunk. False if the chunk did not exist at the current location in the file.

## See Also


#### Reference
<a href="T_Rhino_FileIO_BinaryArchiveReader">BinaryArchiveReader Class</a><br /><a href="Overload_Rhino_FileIO_BinaryArchiveReader_BeginRead3dmChunk">BeginRead3dmChunk Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />