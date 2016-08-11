# File3dm.ReadApplicationData Method 
 

Reads only the application information from an existing 3dm file.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void ReadApplicationData(
	string path,
	out string applicationName,
	out string applicationUrl,
	out string applicationDetails
)
```

**VB**<br />
``` VB
Public Shared Sub ReadApplicationData ( 
	path As String,
	<OutAttribute> ByRef applicationName As String,
	<OutAttribute> ByRef applicationUrl As String,
	<OutAttribute> ByRef applicationDetails As String
)
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A location on disk or network.</dd><dt>applicationName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The application name. This out parameter is assigned during this call.</dd><dt>applicationUrl</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The application URL. This out parameter is assigned during this call.</dd><dt>applicationDetails</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The application details. This out parameter is assigned during this call.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dm">File3dm Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />