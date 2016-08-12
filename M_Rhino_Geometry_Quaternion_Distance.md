# Quaternion.Distance Method 
 

Returns the distance or norm of the difference between two quaternions.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static double Distance(
	Quaternion p,
	Quaternion q
)
```

**VB**<br />
``` VB
Public Shared Function Distance ( 
	p As Quaternion,
	q As Quaternion
) As Double
```


#### Parameters
&nbsp;<dl><dt>p</dt><dd>Type: <a href="T_Rhino_Geometry_Quaternion">Rhino.Geometry.Quaternion</a><br />A quaternion.</dd><dt>q</dt><dd>Type: <a href="T_Rhino_Geometry_Quaternion">Rhino.Geometry.Quaternion</a><br />Another quaternion.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />(p - q).Length()

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />