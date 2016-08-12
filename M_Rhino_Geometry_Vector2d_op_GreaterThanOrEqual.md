# Vector2d.GreaterThanOrEqual Operator 
 

Determines whether the first specified vector comes after (has superior sorting value than) the second vector, or it is equal to it. 
Components have decreasing evaluation priority: first X, then Y.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator >=(
	Vector2d a,
	Vector2d b
)
```

**VB**<br />
``` VB
Public Shared Operator >= ( 
	a As Vector2d,
	b As Vector2d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2d">Rhino.Geometry.Vector2d</a><br />First vector.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2d">Rhino.Geometry.Vector2d</a><br />Second vector.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a.X is larger than b.X, or a.X == b.X and a.Y >= b.Y; otherwise, false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector2d">Vector2d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />