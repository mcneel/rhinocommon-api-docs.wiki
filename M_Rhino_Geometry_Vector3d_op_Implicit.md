# Vector3d&nbsp;Implicit Conversion (Vector3f to Vector3d)
 

Converts a single-precision (float) vector in a double-precision vector, without needing casting.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static implicit operator Vector3d (
	Vector3f vector
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	vector As Vector3f
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />A single-precision vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />The same vector, expressed using double-precision values.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />