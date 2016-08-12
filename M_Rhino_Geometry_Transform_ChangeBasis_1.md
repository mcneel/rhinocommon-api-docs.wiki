# Transform.ChangeBasis Method (Vector3d, Vector3d, Vector3d, Vector3d, Vector3d, Vector3d)
 

Computes a change of basis transformation. A basis change is essentially a remapping of geometry from one coordinate system to another.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform ChangeBasis(
	Vector3d initialBasisX,
	Vector3d initialBasisY,
	Vector3d initialBasisZ,
	Vector3d finalBasisX,
	Vector3d finalBasisY,
	Vector3d finalBasisZ
)
```

**VB**<br />
``` VB
Public Shared Function ChangeBasis ( 
	initialBasisX As Vector3d,
	initialBasisY As Vector3d,
	initialBasisZ As Vector3d,
	finalBasisX As Vector3d,
	finalBasisY As Vector3d,
	finalBasisZ As Vector3d
) As Transform
```


#### Parameters
&nbsp;<dl><dt>initialBasisX</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />can be any 3d basis.</dd><dt>initialBasisY</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />can be any 3d basis.</dd><dt>initialBasisZ</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />can be any 3d basis.</dd><dt>finalBasisX</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />can be any 3d basis.</dd><dt>finalBasisY</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />can be any 3d basis.</dd><dt>finalBasisZ</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />can be any 3d basis.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which orients geometry from one coordinate system to another on success. Transform.Unset on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_ChangeBasis">ChangeBasis Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />