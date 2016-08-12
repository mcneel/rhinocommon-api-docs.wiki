# Ray3d.Inequality Operator 
 

Determines whether two <a href="T_Rhino_Geometry_Ray3d">Ray3d</a> have different values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	Ray3d a,
	Ray3d b
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	a As Ray3d,
	b As Ray3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Ray3d">Rhino.Geometry.Ray3d</a><br />The first <a href="T_Rhino_Geometry_Ray3d">Ray3d</a>.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Ray3d">Rhino.Geometry.Ray3d</a><br />The second <a href="T_Rhino_Geometry_Ray3d">Ray3d</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if position or direction (or both) in the two rays are different; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Ray3d">Ray3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />