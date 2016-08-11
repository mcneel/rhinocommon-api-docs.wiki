# HatchPattern.ReadFromFile Method 
 

Reads hatch pattern definitions from a file.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static HatchPattern[] ReadFromFile(
	string filename,
	bool quiet
)
```

**VB**<br />
``` VB
Public Shared Function ReadFromFile ( 
	filename As String,
	quiet As Boolean
) As HatchPattern()
```


#### Parameters
&nbsp;<dl><dt>filename</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of an existing file. If filename is null or empty, default hatch pattern filename is used.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If file doesn't exist, and quiet is false, an error meesage box is shown.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_HatchPattern">HatchPattern</a>[]<br />An array of hatch patterns. This can be null, but not empty.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_HatchPattern">HatchPattern Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />