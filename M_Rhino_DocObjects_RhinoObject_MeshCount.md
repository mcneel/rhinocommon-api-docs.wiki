# RhinoObject.MeshCount Method 
 

RhinoObjects can have several different types of meshes and different numbers of meshes. A b-rep can have a render and an analysis mesh on each face. A mesh object has a single render mesh and no analysis mesh. Curve, point, and annotation objects have no meshes.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual int MeshCount(
	MeshType meshType,
	MeshingParameters parameters
)
```

**VB**<br />
``` VB
Public Overridable Function MeshCount ( 
	meshType As MeshType,
	parameters As MeshingParameters
) As Integer
```


#### Parameters
&nbsp;<dl><dt>meshType</dt><dd>Type: <a href="T_Rhino_Geometry_MeshType">Rhino.Geometry.MeshType</a><br />type of mesh to count</dd><dt>parameters</dt><dd>Type: <a href="T_Rhino_Geometry_MeshingParameters">Rhino.Geometry.MeshingParameters</a><br />if not null and if the object can change its mesh (like a brep), then only meshes that were created with these mesh parameters are counted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />number of meshes

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />