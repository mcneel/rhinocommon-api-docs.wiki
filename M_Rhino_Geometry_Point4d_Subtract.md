# Point4d.Subtract Method 
 

Subtracts the second point from the first point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point4d Subtract(
	Point4d point1,
	Point4d point2
)
```

**VB**<br />
``` VB
Public Shared Function Subtract ( 
	point1 As Point4d,
	point2 As Point4d
) As Point4d
```


#### Parameters
&nbsp;<dl><dt>point1</dt><dd>Type: <a href="T_Rhino_Geometry_Point4d">Rhino.Geometry.Point4d</a><br />First point.</dd><dt>point2</dt><dd>Type: <a href="T_Rhino_Geometry_Point4d">Rhino.Geometry.Point4d</a><br />Second point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point4d">Point4d</a><br />A new point that results from the weighted subtraction of point2 from point1.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point4d">Point4d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />