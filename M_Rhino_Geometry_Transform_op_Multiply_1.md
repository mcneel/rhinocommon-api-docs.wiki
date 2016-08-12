# Transform.Multiply Operator (Transform, Transform)
 

Multiplies (combines) two transformations.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform operator *(
	Transform a,
	Transform b
)
```

**VB**<br />
``` VB
Public Shared Operator * ( 
	a As Transform,
	b As Transform
) As Transform
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />First transformation.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Second transformation.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix that combines the effect of both input transformations. The resulting Transform gives the same result as though you'd first apply A then B.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_op_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />