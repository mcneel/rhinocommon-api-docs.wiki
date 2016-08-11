# RhinoObject.CreateMeshes Method 
 

Create meshes used to render and analyze surface and polysrf objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual int CreateMeshes(
	MeshType meshType,
	MeshingParameters parameters,
	bool ignoreCustomParameters
)
```

**VB**<br />
``` VB
Public Overridable Function CreateMeshes ( 
	meshType As MeshType,
	parameters As MeshingParameters,
	ignoreCustomParameters As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>meshType</dt><dd>Type: <a href="T_Rhino_Geometry_MeshType">Rhino.Geometry.MeshType</a><br />type of meshes to create</dd><dt>parameters</dt><dd>Type: <a href="T_Rhino_Geometry_MeshingParameters">Rhino.Geometry.MeshingParameters</a><br />in parameters that control the quality of the meshes that are created</dd><dt>ignoreCustomParameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Default should be false. Should the object ignore any custom meshing parameters on the object's attributes</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />number of meshes created

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />