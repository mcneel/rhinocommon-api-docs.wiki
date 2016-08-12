# Vector3d.Multiply Method (Vector3d, Vector3d)
 

Multiplies two vectors together, returning the dot product (or inner product). This differs from the cross product. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double Multiply(
	Vector3d vector1,
	Vector3d vector2
)
```

**VB**<br />
``` VB
Public Shared Function Multiply ( 
	vector1 As Vector3d,
	vector2 As Vector3d
) As Double
```


#### Parameters
&nbsp;<dl><dt>vector1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector.</dd><dt>vector2</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A second vector.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A value that results from the evaluation of v1.X*v2.X + v1.Y*v2.Y + v1.Z*v2.Z. 
This value equals v1.Length * v2.Length * cos(alpha), where alpha is the angle between vectors.


## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3d_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />