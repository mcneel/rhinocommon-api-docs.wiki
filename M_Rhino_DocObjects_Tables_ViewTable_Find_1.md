# ViewTable.Find Method (String, Boolean)
 

Finds a view in this document with a main viewport that has a given name. Note that there may be multiple views in this document that have the same name. This function only returns the first view found. If you want to find all the views with a given name, use the GetViewList function and iterate through the views.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoView Find(
	string mainViewportName,
	bool compareCase
)
```

**VB**<br />
``` VB
Public Function Find ( 
	mainViewportName As String,
	compareCase As Boolean
) As RhinoView
```


#### Parameters
&nbsp;<dl><dt>mainViewportName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the main viewport.</dd><dt>compareCase</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if capitalization influences comparison; otherwise, false.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Display_RhinoView">RhinoView</a><br />A Rhino view on success; null on error.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ViewTable">ViewTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ViewTable_Find">Find Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />