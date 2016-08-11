# ObjectTable.AddTextDot Method (TextDot, ObjectAttributes)
 

Adds a text dot object to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddTextDot(
	TextDot dot,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddTextDot ( 
	dot As TextDot,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>dot</dt><dd>Type: <a href="T_Rhino_Geometry_TextDot">Rhino.Geometry.TextDot</a><br />A text dot that will be copied.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to text dot.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The Guid of the newly added object or Guid.Empty on failure.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddTextDot">AddTextDot Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />