# StringTable.GetEntryNames Method 
 

Return list of all entry names for a given section of user data strings in the document.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public string[] GetEntryNames(
	string section
)
```

**VB**<br />
``` VB
Public Function GetEntryNames ( 
	section As String
) As String()
```


#### Parameters
&nbsp;<dl><dt>section</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The section from which to retrieve section names.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />An array of section names. This can be empty, but not null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_StringTable">StringTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />