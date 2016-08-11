# ObjectTable.AddMesh Method (Mesh, ObjectAttributes)
 

Adds a mesh object to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddMesh(
	Mesh mesh,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddMesh ( 
	mesh As Mesh,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />A duplicate of this mesh is added to Rhino.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes that will be linked with the mesh object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddMesh">AddMesh Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />