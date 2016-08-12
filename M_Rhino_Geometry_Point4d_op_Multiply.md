# Point4d.Multiply Operator (Point4d, Point4d)
 

Multiplies two <a href="T_Rhino_Geometry_Point4d">Point4d</a> together, returning the dot (internal) product of the two. This is not the cross product.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double operator *(
	Point4d point1,
	Point4d point2
)
```

**VB**<br />
``` VB
Public Shared Operator * ( 
	point1 As Point4d,
	point2 As Point4d
) As Double
```


#### Parameters
&nbsp;<dl><dt>point1</dt><dd>Type: <a href="T_Rhino_Geometry_Point4d">Rhino.Geometry.Point4d</a><br />The first point.</dd><dt>point2</dt><dd>Type: <a href="T_Rhino_Geometry_Point4d">Rhino.Geometry.Point4d</a><br />The second point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A value that results from the coordinatewise multiplication of point1 and point2.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point4d">Point4d Structure</a><br /><a href="Overload_Rhino_Geometry_Point4d_op_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />