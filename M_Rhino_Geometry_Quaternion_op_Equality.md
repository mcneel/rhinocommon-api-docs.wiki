# Quaternion.Equality Operator 
 

Determines whether two quaternions have the same value.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator ==(
	Quaternion a,
	Quaternion b
)
```

**VB**<br />
``` VB
Public Shared Operator = ( 
	a As Quaternion,
	b As Quaternion
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Quaternion">Rhino.Geometry.Quaternion</a><br />A quaternion.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Quaternion">Rhino.Geometry.Quaternion</a><br />Another quaternion.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the quaternions have exactly equal coefficients; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />