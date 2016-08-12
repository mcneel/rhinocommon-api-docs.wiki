# Point3d&nbsp;Implicit Conversion (Point3d to ControlPoint)
 

Converts a point in a control point, without needing casting.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static implicit operator ControlPoint (
	Point3d pt
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	pt As Point3d
) As ControlPoint
```


#### Parameters
&nbsp;<dl><dt>pt</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_ControlPoint">ControlPoint</a><br />The control point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="Overload_Rhino_Geometry_Point3d_op_Implicit">Implicit Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />