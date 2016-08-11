# StringTable.Delete Method (String, String)
 

Removes user data strings from the document.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Delete(
	string section,
	string entry
)
```

**VB**<br />
``` VB
Public Sub Delete ( 
	section As String,
	entry As String
)
```


#### Parameters
&nbsp;<dl><dt>section</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />name of section to delete. If null, all sections will be deleted.</dd><dt>entry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />name of entry to delete. If null, all entries will be deleted for a given section.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_StringTable">StringTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_StringTable_Delete">Delete Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />