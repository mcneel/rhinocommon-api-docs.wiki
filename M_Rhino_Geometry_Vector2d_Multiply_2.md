# Vector2d.Multiply Method (Double, Vector2d)
 

Multiplies a vector by a number, having the effect of scaling it. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector2d Multiply(
	double t,
	Vector2d vector
)
```

**VB**<br />
``` VB
Public Shared Function Multiply ( 
	t As Double,
	vector As Vector2d
) As Vector2d
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A number.</dd><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2d">Rhino.Geometry.Vector2d</a><br />A vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector2d">Vector2d</a><br />A new vector that is the original vector coordinatewise multiplied by t.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector2d">Vector2d Structure</a><br /><a href="Overload_Rhino_Geometry_Vector2d_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />