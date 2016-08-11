# CustomObjectGrips.OnUpdateMesh Method 
 

Just before Rhino shades an object with grips on, it calls this method to update the display meshes. Grips that modify surface or mesh objects must override this function and modify the display meshes here.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void OnUpdateMesh(
	MeshType meshType
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnUpdateMesh ( 
	meshType As MeshType
)
```


#### Parameters
&nbsp;<dl><dt>meshType</dt><dd>Type: <a href="T_Rhino_Geometry_MeshType">Rhino.Geometry.MeshType</a><br />The mesh type being updated.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_CustomObjectGrips">CustomObjectGrips Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />