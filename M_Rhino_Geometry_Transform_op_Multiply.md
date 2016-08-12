# Transform.Multiply Operator (Transform, Point3d)
 

Multiplies a transformation by a point and gets a new point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point3d operator *(
	Transform m,
	Point3d p
)
```

**VB**<br />
``` VB
Public Shared Operator * ( 
	m As Transform,
	p As Point3d
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>m</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />A transformation.</dd><dt>p</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The tranformed point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_op_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />