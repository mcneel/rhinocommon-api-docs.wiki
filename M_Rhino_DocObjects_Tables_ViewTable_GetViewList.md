# ViewTable.GetViewList Method 
 

Gets an array of all the views.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoView[] GetViewList(
	bool includeStandardViews,
	bool includePageViews
)
```

**VB**<br />
``` VB
Public Function GetViewList ( 
	includeStandardViews As Boolean,
	includePageViews As Boolean
) As RhinoView()
```


#### Parameters
&nbsp;<dl><dt>includeStandardViews</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if "Right", "Perspective", etc., view should be included; false otherwise.</dd><dt>includePageViews</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if page-related views should be included; false otherwise.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Display_RhinoView">RhinoView</a>[]<br />A array of Rhino views. This array can be emptry, but not null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ViewTable">ViewTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />