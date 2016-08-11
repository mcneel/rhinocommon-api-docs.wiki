# File3dm.ReadWithLog Method (String, File3dm.TableTypeFilter, File3dm.ObjectTypeFilter, String)
 

Reads a 3dm file from a specified location.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static File3dm ReadWithLog(
	string path,
	File3dm.TableTypeFilter tableTypeFilterFilter,
	File3dm.ObjectTypeFilter objectTypeFilter,
	out string errorLog
)
```

**VB**<br />
``` VB
Public Shared Function ReadWithLog ( 
	path As String,
	tableTypeFilterFilter As File3dm.TableTypeFilter,
	objectTypeFilter As File3dm.ObjectTypeFilter,
	<OutAttribute> ByRef errorLog As String
) As File3dm
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file to read.</dd><dt>tableTypeFilterFilter</dt><dd>Type: <a href="T_Rhino_FileIO_File3dm_TableTypeFilter">Rhino.FileIO.File3dm.TableTypeFilter</a><br />If tableTypeFilterFilter is None, then everything in the archive is read. Otherwise tableTypeFilterFilter identifies what tables should be read.</dd><dt>objectTypeFilter</dt><dd>Type: <a href="T_Rhino_FileIO_File3dm_ObjectTypeFilter">Rhino.FileIO.File3dm.ObjectTypeFilter</a><br />If objectTypeFilter is not None, then is a filter made by bitwise oring values to select which types of objects will be read from the model object table.</dd><dt>errorLog</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Any archive reading errors are logged here.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_FileIO_File3dm">File3dm</a><br />new File3dm on success, null on error.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>If path does not exist.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dm">File3dm Class</a><br /><a href="Overload_Rhino_FileIO_File3dm_ReadWithLog">ReadWithLog Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />