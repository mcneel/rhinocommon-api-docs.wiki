# ViewTable.Add Method 
 

Constructs a new Rhino view and, at the same time, adds it to the list.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoView Add(
	string title,
	DefinedViewportProjection projection,
	Rectangle position,
	bool floating
)
```

**VB**<br />
``` VB
Public Function Add ( 
	title As String,
	projection As DefinedViewportProjection,
	position As Rectangle,
	floating As Boolean
) As RhinoView
```


#### Parameters
&nbsp;<dl><dt>title</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The title of the new Rhino view.</dd><dt>projection</dt><dd>Type: <a href="T_Rhino_Display_DefinedViewportProjection">Rhino.Display.DefinedViewportProjection</a><br />A basic projection type.</dd><dt>position</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />A position.</dd><dt>floating</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the view floats; false if it is docked.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Display_RhinoView">RhinoView</a><br />The newly constructed Rhino view; or null on error.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ViewTable">ViewTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />