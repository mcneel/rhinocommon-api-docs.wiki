# Point3d.SortAndCullPointList Method 
 

Orders a set of points so they will be connected in a "reasonable polyline" order. 
Also, removes points from the list if their common distance exceeds a specified threshold.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point3d[] SortAndCullPointList(
	IEnumerable<Point3d> points,
	double minimumDistance
)
```

**VB**<br />
``` VB
Public Shared Function SortAndCullPointList ( 
	points As IEnumerable(Of Point3d),
	minimumDistance As Double
) As Point3d()
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A list, an array or any enumerable of <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</dd><dt>minimumDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Minimum allowed distance among a pair of points. If points are closer than this, only one of them will be kept.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>[]<br />The new array of sorted and culled points.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />