# File3dmObjectTable.AddTextDot Method (TextDot, ObjectAttributes)
 

Adds a text dot object to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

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
&nbsp;<dl><dt>dot</dt><dd>Type: <a href="T_Rhino_Geometry_TextDot">Rhino.Geometry.TextDot</a><br />The text dot.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to link with curve.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddTextDot">AddTextDot Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />