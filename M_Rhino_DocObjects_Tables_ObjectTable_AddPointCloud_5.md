# ObjectTable.AddPointCloud Method (IEnumerable(Point3d), ObjectAttributes, HistoryRecord, Boolean)
 

Adds a point cloud object to the document.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddPointCloud(
	IEnumerable<Point3d> points,
	ObjectAttributes attributes,
	HistoryRecord history,
	bool reference
)
```

**VB**<br />
``` VB
Public Function AddPointCloud ( 
	points As IEnumerable(Of Point3d),
	attributes As ObjectAttributes,
	history As HistoryRecord,
	reference As Boolean
) As Guid
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A list, an array or any enumerable set of points</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to point cloud. null is acceptable</dd><dt>history</dt><dd>Type: <a href="T_Rhino_DocObjects_HistoryRecord">Rhino.DocObjects.HistoryRecord</a><br />history associated with this pointcloud. null is acceptable</dd><dt>reference</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the object is from a reference file. Reference objects do not persist in archives</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddPointCloud">AddPointCloud Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />