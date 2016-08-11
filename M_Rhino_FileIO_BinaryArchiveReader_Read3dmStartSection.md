# BinaryArchiveReader.Read3dmStartSection Method 
 

\[Missing <summary> documentation for "M:Rhino.FileIO.BinaryArchiveReader.Read3dmStartSection(System.Int32@,System.String@)"\]

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Read3dmStartSection(
	out int version,
	out string comment
)
```

**VB**<br />
``` VB
Public Function Read3dmStartSection ( 
	<OutAttribute> ByRef version As Integer,
	<OutAttribute> ByRef comment As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>version</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />.3dm file version (2, 3, 4, 5 or 50)</dd><dt>comment</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String with application name, et cetera. This information is primarily used when debugging files that contain problems. McNeel and Associates stores application name, application version, compile date, and the OS in use when file was written.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success

## See Also


#### Reference
<a href="T_Rhino_FileIO_BinaryArchiveReader">BinaryArchiveReader Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />