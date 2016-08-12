# Vector3f.Negate Method 
 

Computes the reversed vector. 
(Provided for languages that do not support operator overloading. You can use the - unary operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3f Negate(
	Vector3f vector
)
```

**VB**<br />
``` VB
Public Shared Function Negate ( 
	vector As Vector3f
) As Vector3f
```


#### Parameters
&nbsp;<dl><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />A vector to negate.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3f">Vector3f</a><br />A new vector where all components were multiplied by -1.

## Remarks
This is similar to <a href="M_Rhino_Geometry_Vector3f_Reverse">Reverse()</a>, but is static for CLR compliance, and with default name.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />