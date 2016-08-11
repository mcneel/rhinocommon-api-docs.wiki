# GripObject.GetGripDirections Method 
 

Sometimes grips have directions. These directions can have any length and do not have to be orthoganal.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetGripDirections(
	out Vector3d u,
	out Vector3d v,
	out Vector3d normal
)
```

**VB**<br />
``` VB
Public Function GetGripDirections ( 
	<OutAttribute> ByRef u As Vector3d,
	<OutAttribute> ByRef v As Vector3d,
	<OutAttribute> ByRef normal As Vector3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />u direction</dd><dt>v</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />v direction</dd><dt>normal</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />normal direction</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the grip has directions.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_GripObject">GripObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />