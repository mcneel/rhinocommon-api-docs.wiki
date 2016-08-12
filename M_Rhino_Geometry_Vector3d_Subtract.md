# Vector3d.Subtract Method 
 

Subtracts the second vector from the first one. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3d Subtract(
	Vector3d vector1,
	Vector3d vector2
)
```

**VB**<br />
``` VB
Public Shared Function Subtract ( 
	vector1 As Vector3d,
	vector2 As Vector3d
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>vector1</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector.</dd><dt>vector2</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A second vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />A new vector that results from the componentwise difference of vector1 - vector2.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />