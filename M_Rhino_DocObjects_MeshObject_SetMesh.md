# MeshObject.SetMesh Method 
 

Only for developers who are defining custom subclasses of MeshObject. Directly sets the internal mesh geometry for this object. Note that this function does not work with Rhino's "undo".

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected Mesh SetMesh(
	Mesh mesh
)
```

**VB**<br />
``` VB
Protected Function SetMesh ( 
	mesh As Mesh
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />\[Missing <param name="mesh"/> documentation for "M:Rhino.DocObjects.MeshObject.SetMesh(Rhino.Geometry.Mesh)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />The old mesh geometry that was set for this object

## Remarks
Note that this function does not work with Rhino's "undo". The typical approach for adjusting the mesh geometry is to modify the object that you get when you call the MeshGeometry property and then call CommitChanges.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MeshObject">MeshObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />