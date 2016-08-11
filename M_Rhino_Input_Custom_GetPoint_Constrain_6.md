# GetPoint.Constrain Method (Mesh, Boolean)
 

Constrains the picked point to lie on a mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Constrain(
	Mesh mesh,
	bool allowPickingPointOffObject
)
```

**VB**<br />
``` VB
Public Function Constrain ( 
	mesh As Mesh,
	allowPickingPointOffObject As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />A mesh to use as constraint.</dd><dt>allowPickingPointOffObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />defines whether the point pick is allowed to happen off object. When false, a "no no" cursor is shown when the cursor is not on the object. When true, a normal point picking cursor is used and the marker is visible also when the cursor is not on the object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if constraint could be applied.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="Overload_Rhino_Input_Custom_GetPoint_Constrain">Constrain Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />