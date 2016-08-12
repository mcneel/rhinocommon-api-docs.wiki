# Vector3f.Divide Method (Vector3f, Double)
 

Divides a <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> by a number, having the effect of shrinking it, t times. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3f Divide(
	Vector3f vector,
	double t
)
```

**VB**<br />
``` VB
Public Shared Function Divide ( 
	vector As Vector3f,
	t As Double
) As Vector3f
```


#### Parameters
&nbsp;<dl><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />A vector.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A number.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3f">Vector3f</a><br />A new vector that is componentwise divided by t.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="Overload_Rhino_Geometry_Vector3f_Divide">Divide Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />