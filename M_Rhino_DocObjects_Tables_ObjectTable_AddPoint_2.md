# ObjectTable.AddPoint Method (Point3d, ObjectAttributes, HistoryRecord, Boolean)
 

Adds a point object to the document

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddPoint(
	Point3d point,
	ObjectAttributes attributes,
	HistoryRecord history,
	bool reference
)
```

**VB**<br />
``` VB
Public Function AddPoint ( 
	point As Point3d,
	attributes As ObjectAttributes,
	history As HistoryRecord,
	reference As Boolean
) As Guid
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />location of point</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />attributes to apply to point. null is acceptible</dd><dt>history</dt><dd>Type: <a href="T_Rhino_DocObjects_HistoryRecord">Rhino.DocObjects.HistoryRecord</a><br />history associated with this point. null is acceptable</dd><dt>reference</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the object is from a reference file. Reference objects do not persist in archives</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddPoint">AddPoint Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />