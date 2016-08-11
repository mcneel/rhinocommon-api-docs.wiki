# File3dmObjectTable.AddTextDot Method (String, Point3d, ObjectAttributes)
 

Adds a text dot object to the table.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddTextDot(
	string text,
	Point3d location,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddTextDot ( 
	text As String,
	location As Point3d,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text.</dd><dt>location</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The location.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to link with curve.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddTextDot">AddTextDot Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />