# ObjectTable.AddText Method (Text3d, ObjectAttributes)
 

Adds an annotation text object to the document.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddText(
	Text3d text3d,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddText ( 
	text3d As Text3d,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>text3d</dt><dd>Type: <a href="T_Rhino_Display_Text3d">Rhino.Display.Text3d</a><br />The text object to add.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Object Attributes.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The Guid of the newly added object or Guid.Empty on failure.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddText">AddText Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />