# Point3d&nbsp;Implicit Conversion (Point3f to Point3d)
 

Converts a single-precision point in a double-precision point, without needing casting.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static implicit operator Point3d (
	Point3f point
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	point As Point3f
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />A point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The resulting point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="Overload_Rhino_Geometry_Point3d_op_Implicit">Implicit Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />