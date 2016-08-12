# Point3d.ArePointsCoplanar Method 
 

Determines whether a set of points is coplanar within a given tolerance.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool ArePointsCoplanar(
	IEnumerable<Point3d> points,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function ArePointsCoplanar ( 
	points As IEnumerable(Of Point3d),
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A list, an array or any enumerable of <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A tolerance value. A default might be RhinoMath.ZeroTolerance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if points are on the same plane; false otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />