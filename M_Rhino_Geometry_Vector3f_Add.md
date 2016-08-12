# Vector3f.Add Method (Point3f, Vector3f)
 

Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point3f Add(
	Point3f point,
	Vector3f vector
)
```

**VB**<br />
``` VB
Public Shared Function Add ( 
	point As Point3f,
	vector As Vector3f
) As Point3f
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />A point.</dd><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />A vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3f">Point3f</a><br />A new point that results from the addition of point and vector.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3f_Add">Add Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />