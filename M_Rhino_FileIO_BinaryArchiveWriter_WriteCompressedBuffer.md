# BinaryArchiveWriter.WriteCompressedBuffer Method 
 

Writes a list, an array, or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> to the archive as a compressed buffer. 
The return will always be an array.


**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void WriteCompressedBuffer(
	IEnumerable<byte> value
)
```

**VB**<br />
``` VB
Public Sub WriteCompressedBuffer ( 
	value As IEnumerable(Of Byte)
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)<br />A value to write.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_FileIO_BinaryArchiveWriter">BinaryArchiveWriter Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />