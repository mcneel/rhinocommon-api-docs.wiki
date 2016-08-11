# Vector3d.Divide Method 
 

Divides a <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> by a number, having the effect of shrinking it. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Vector3d Divide(
	Vector3d vector,
	double t
)
```

**VB**<br />
``` VB
Public Shared Function Divide ( 
	vector As Vector3d,
	t As Double
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>vector</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A number.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />A new vector that is componentwise divided by t.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />