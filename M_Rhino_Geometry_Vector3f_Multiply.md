# Vector3f.Multiply Method (Vector3f, Vector3f)
 

Multiplies two <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> together, returning the dot (internal) product of the two. This is not the cross product. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double Multiply(
	Vector3f point1,
	Vector3f point2
)
```

**VB**<br />
``` VB
Public Shared Function Multiply ( 
	point1 As Vector3f,
	point2 As Vector3f
) As Double
```


#### Parameters
&nbsp;<dl><dt>point1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />The first point.</dd><dt>point2</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />The second point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A value that results from the coordinatewise multiplication of point1 and point2.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3f_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />