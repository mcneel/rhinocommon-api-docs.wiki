# ViewTable.AddPageView Method (String)
 

Constructs a new page view with a given title and, at the same time, adds it to the list.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoPageView AddPageView(
	string title
)
```

**VB**<br />
``` VB
Public Function AddPageView ( 
	title As String
) As RhinoPageView
```


#### Parameters
&nbsp;<dl><dt>title</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />If null or empty, a name will be generated as "Page #" where # is the largest page number.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Display_RhinoPageView">RhinoPageView</a><br />The newly created page view on success; or null on error.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ViewTable">ViewTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ViewTable_AddPageView">AddPageView Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />