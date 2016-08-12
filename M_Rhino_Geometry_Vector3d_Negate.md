# Vector3d.Negate Method 
 

Computes the reversed vector. 
(Provided for languages that do not support operator overloading. You can use the - unary operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3d Negate(
	Vector3d vector
)
```

**VB**<br />
``` VB
Public Shared Function Negate ( 
	vector As Vector3d
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector to negate.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />A new vector where all components were multiplied by -1.

## Remarks
Similar to <a href="M_Rhino_Geometry_Vector3d_Reverse">Reverse()</a>, but static for CLR compliance.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />