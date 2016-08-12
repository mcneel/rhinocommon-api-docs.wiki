# Point2f.GreaterThanOrEqual Operator 
 

Determines whether the first specified <a href="T_Rhino_Geometry_Point2f">Point2f</a> comes after (has superior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator >=(
	Point2f a,
	Point2f b
)
```

**VB**<br />
``` VB
Public Shared Operator >= ( 
	a As Point2f,
	b As Point2f
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Point2f">Rhino.Geometry.Point2f</a><br />First point.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Point2f">Rhino.Geometry.Point2f</a><br />Second point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a.X is larger than b.X, or a.X == b.X and a.Y >= b.Y; otherwise, false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point2f">Point2f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />