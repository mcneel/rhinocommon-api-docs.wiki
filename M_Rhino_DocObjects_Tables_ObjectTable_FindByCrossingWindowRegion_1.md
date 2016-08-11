# ObjectTable.FindByCrossingWindowRegion Method (RhinoViewport, IEnumerable(Point3d), Boolean, ObjectType)
 

Finds objects bounded by a polyline region

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] FindByCrossingWindowRegion(
	RhinoViewport viewport,
	IEnumerable<Point3d> region,
	bool inside,
	ObjectType filter
)
```

**VB**<br />
``` VB
Public Function FindByCrossingWindowRegion ( 
	viewport As RhinoViewport,
	region As IEnumerable(Of Point3d),
	inside As Boolean,
	filter As ObjectType
) As RhinoObject()
```


#### Parameters
&nbsp;<dl><dt>viewport</dt><dd>Type: <a href="T_Rhino_Display_RhinoViewport">Rhino.Display.RhinoViewport</a><br />viewport to use for selection</dd><dt>region</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />list of points that define the</dd><dt>inside</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />should objects returned be the ones inside of this region (or outside)</dd><dt>filter</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectType">Rhino.DocObjects.ObjectType</a><br />filter down list by object type</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />An array of RhinoObjects that are inside of this region

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_FindByCrossingWindowRegion">FindByCrossingWindowRegion Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />