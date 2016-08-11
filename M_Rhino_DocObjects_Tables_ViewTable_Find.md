# ViewTable.Find Method (Guid)
 

Finds a view in this document with a given main viewport Id.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoView Find(
	Guid mainViewportId
)
```

**VB**<br />
``` VB
Public Function Find ( 
	mainViewportId As Guid
) As RhinoView
```


#### Parameters
&nbsp;<dl><dt>mainViewportId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The ID of the main viewport looked for.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Display_RhinoView">RhinoView</a><br />View on success. null if the view could not be found in this document.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ViewTable">ViewTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ViewTable_Find">Find Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />