# Vector3f.Multiply Operator (Vector3f, Single)
 

Multiplies a vector by a number, having the effect of scaling it.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3f operator *(
	Vector3f vector,
	float t
)
```

**VB**<br />
``` VB
Public Shared Operator * ( 
	vector As Vector3f,
	t As Single
) As Vector3f
```


#### Parameters
&nbsp;<dl><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />A vector.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />A number.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3f">Vector3f</a><br />A new vector that is the original vector coordinatewise multiplied by t.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3f_op_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />