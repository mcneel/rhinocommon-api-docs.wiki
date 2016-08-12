# Vector2f.Multiply Method 
 

Multiplies two <a href="T_Rhino_Geometry_Vector2f">Vector2f</a> together, returning the dot (internal) product of the two. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double Multiply(
	Vector2f point1,
	Vector2f point2
)
```

**VB**<br />
``` VB
Public Shared Function Multiply ( 
	point1 As Vector2f,
	point2 As Vector2f
) As Double
```


#### Parameters
&nbsp;<dl><dt>point1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2f">Rhino.Geometry.Vector2f</a><br />The first point.</dd><dt>point2</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2f">Rhino.Geometry.Vector2f</a><br />The second point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A value that results from the coordinatewise multiplication of point1 and point2.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector2f">Vector2f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />