# Vector2d.Multiply Method (Vector2d, Vector2d)
 

Multiplies two vectors together, returning the dot product (or inner product). 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double Multiply(
	Vector2d vector1,
	Vector2d vector2
)
```

**VB**<br />
``` VB
Public Shared Function Multiply ( 
	vector1 As Vector2d,
	vector2 As Vector2d
) As Double
```


#### Parameters
&nbsp;<dl><dt>vector1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2d">Rhino.Geometry.Vector2d</a><br />A vector.</dd><dt>vector2</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2d">Rhino.Geometry.Vector2d</a><br />A second vector.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A value that results from the evaluation of v1.X*v2.X + v1.Y*v2.Y. 
This value equals v1.Length * v2.Length * cos(alpha), where alpha is the angle between vectors.


## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector2d">Vector2d Structure</a><br /><a href="Overload_Rhino_Geometry_Vector2d_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />