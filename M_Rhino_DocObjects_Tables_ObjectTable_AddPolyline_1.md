# ObjectTable.AddPolyline Method (IEnumerable(Point3d), ObjectAttributes)
 

Adds a polyline object to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddPolyline(
	IEnumerable<Point3d> points,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddPolyline ( 
	points As IEnumerable(Of Point3d),
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A <a href="T_Rhino_Geometry_Polyline">Polyline</a>; a list, an array, or any enumerable set of <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />attributes to apply to line.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddPolyline">AddPolyline Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />