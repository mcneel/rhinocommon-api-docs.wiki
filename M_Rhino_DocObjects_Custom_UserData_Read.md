# UserData.Read Method 
 

Reads the content of this data from a stream archive.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual bool Read(
	BinaryArchiveReader archive
)
```

**VB**<br />
``` VB
Protected Overridable Function Read ( 
	archive As BinaryArchiveReader
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>archive</dt><dd>Type: <a href="T_Rhino_FileIO_BinaryArchiveReader">Rhino.FileIO.BinaryArchiveReader</a><br />An archive.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the data was successfully written. The default implementation always returns false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_UserData">UserData Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />