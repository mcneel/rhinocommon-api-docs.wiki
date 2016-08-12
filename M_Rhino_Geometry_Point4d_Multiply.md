# Point4d.Multiply Method 
 

Multiplies a point by a number. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point4d Multiply(
	Point4d point,
	double d
)
```

**VB**<br />
``` VB
Public Shared Function Multiply ( 
	point As Point4d,
	d As Double
) As Point4d
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point4d">Rhino.Geometry.Point4d</a><br />A point.</dd><dt>d</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A number.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point4d">Point4d</a><br />A new point that results from the coordinatewise multiplication of point with d.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point4d">Point4d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />