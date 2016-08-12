# Vector3d.Multiply Method (Double, Vector3d)
 

Multiplies a vector by a number, having the effect of scaling it. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3d Multiply(
	double t,
	Vector3d vector
)
```

**VB**<br />
``` VB
Public Shared Function Multiply ( 
	t As Double,
	vector As Vector3d
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A number.</dd><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />A new vector that is the original vector coordinatewise multiplied by t.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3d_Multiply">Multiply Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />