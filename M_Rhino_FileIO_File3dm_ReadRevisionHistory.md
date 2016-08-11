# File3dm.ReadRevisionHistory Method 
 

Quickly check a file for it's revision information. This function does not read the entire file, just what it needs to get revision information out

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool ReadRevisionHistory(
	string path,
	out string createdBy,
	out string lastEditedBy,
	out int revision,
	out DateTime createdOn,
	out DateTime lastEditedOn
)
```

**VB**<br />
``` VB
Public Shared Function ReadRevisionHistory ( 
	path As String,
	<OutAttribute> ByRef createdBy As String,
	<OutAttribute> ByRef lastEditedBy As String,
	<OutAttribute> ByRef revision As Integer,
	<OutAttribute> ByRef createdOn As DateTime,
	<OutAttribute> ByRef lastEditedOn As DateTime
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />path to the 3dm file</dd><dt>createdBy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />original author of the file</dd><dt>lastEditedBy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />last person to edit the file</dd><dt>revision</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />which revision this file is at</dd><dt>createdOn</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />date file was created (DateTime.MinValue if not set in file)</dd><dt>lastEditedOn</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />date file was last edited (DateTime.MinValue if not set in file)</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dm">File3dm Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />