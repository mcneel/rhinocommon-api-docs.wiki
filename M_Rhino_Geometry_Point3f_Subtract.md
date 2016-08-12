# Point3f.Subtract Method 
 

Subtracts a point from another point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3f Subtract(
	Point3f point1,
	Point3f point2
)
```

**VB**<br />
``` VB
Public Shared Function Subtract ( 
	point1 As Point3f,
	point2 As Point3f
) As Vector3f
```


#### Parameters
&nbsp;<dl><dt>point1</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />A point.</dd><dt>point2</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />Another point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3f">Vector3f</a><br />A new vector that is the difference of point minus vector.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3f">Point3f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />