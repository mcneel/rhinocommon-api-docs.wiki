# Plane.Inequality Operator 
 

Determines if two planes are different.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	Plane a,
	Plane b
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	a As Plane,
	b As Plane
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A first plane.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A second plane.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the two planes have any different componet components; false otherwise.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Plane">Plane Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />