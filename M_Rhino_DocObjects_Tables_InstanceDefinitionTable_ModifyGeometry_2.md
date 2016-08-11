# InstanceDefinitionTable.ModifyGeometry Method (Int32, IEnumerable(GeometryBase), IEnumerable(ObjectAttributes))
 

Modifies the instance definition geometry and replaces all references to the current definition with references to the new definition.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool ModifyGeometry(
	int idefIndex,
	IEnumerable<GeometryBase> newGeometry,
	IEnumerable<ObjectAttributes> newAttributes
)
```

**VB**<br />
``` VB
Public Function ModifyGeometry ( 
	idefIndex As Integer,
	newGeometry As IEnumerable(Of GeometryBase),
	newAttributes As IEnumerable(Of ObjectAttributes)
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>idefIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the instance definition to be modified.</dd><dt>newGeometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>)<br />The new geometry.</dd><dt>newAttributes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes</a>)<br />The new attributes.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if operation succeeded.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_InstanceDefinitionTable_ModifyGeometry">ModifyGeometry Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />