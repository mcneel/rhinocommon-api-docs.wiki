# File3dm.ReadWithLog Method (String, String)
 

Read a 3dm file from a specified location and log any archive reading errors.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static File3dm ReadWithLog(
	string path,
	out string errorLog
)
```

**VB**<br />
``` VB
Public Shared Function ReadWithLog ( 
	path As String,
	<OutAttribute> ByRef errorLog As String
) As File3dm
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file to read.</dd><dt>errorLog</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Any archive reading errors are logged here.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_FileIO_File3dm">File3dm</a><br />New File3dm on success, null on error.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>If path does not exist.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dm">File3dm Class</a><br /><a href="Overload_Rhino_FileIO_File3dm_ReadWithLog">ReadWithLog Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />