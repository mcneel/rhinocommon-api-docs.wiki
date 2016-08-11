# File3dmObjectTable.AddPoint Method (Point3d, ObjectAttributes)
 

Adds a point object to the document.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddPoint(
	Point3d point,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddPoint ( 
	point As Point3d,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A location for point.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />attributes to apply to point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddPoint">AddPoint Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />