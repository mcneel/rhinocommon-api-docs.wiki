# BinaryArchiveReader.Dump3dmChunk Method 
 

Fnction for studying contents of a file. The primary use is as an aid to help dig through files that have been damaged (bad disks, transmission errors, etc.) If an error is found, a line that begins with the word "ERROR" is printed.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public uint Dump3dmChunk(
	TextLog log
)
```

**VB**<br />
``` VB
Public Function Dump3dmChunk ( 
	log As TextLog
) As UInteger
```


#### Parameters
&nbsp;<dl><dt>log</dt><dd>Type: <a href="T_Rhino_FileIO_TextLog">Rhino.FileIO.TextLog</a><br />log where information is printed to</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />0 if something went wrong, otherwise the typecode of the chunk that was just studied.

## See Also


#### Reference
<a href="T_Rhino_FileIO_BinaryArchiveReader">BinaryArchiveReader Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />