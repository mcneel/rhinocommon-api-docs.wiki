# Point3d.LessThanOrEqual Operator 
 

Determines whether the first specified point comes before (has inferior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y, then Z.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator <=(
	Point3d a,
	Point3d b
)
```

**VB**<br />
``` VB
Public Shared Operator <= ( 
	a As Point3d,
	b As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The first point.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The second point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a.X is smaller than b.X, or a.X == b.X and a.Y is smaller than b.Y, or a.X == b.X and a.Y == b.Y and a.Z <= b.Z; otherwise, false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />