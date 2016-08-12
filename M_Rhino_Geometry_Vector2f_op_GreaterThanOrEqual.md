# Vector2f.GreaterThanOrEqual Operator 
 

Determines whether the first specified vector comes after (has superior sorting value than) the second vector, or it is equal to it. 
Components have decreasing evaluation priority: first X, then Y.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator >=(
	Vector2f a,
	Vector2f b
)
```

**VB**<br />
``` VB
Public Shared Operator >= ( 
	a As Vector2f,
	b As Vector2f
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2f">Rhino.Geometry.Vector2f</a><br />First vector.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2f">Rhino.Geometry.Vector2f</a><br />Second vector.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a.X is larger than b.X, or a.X == b.X and a.Y >= b.Y; otherwise, false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector2f">Vector2f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />