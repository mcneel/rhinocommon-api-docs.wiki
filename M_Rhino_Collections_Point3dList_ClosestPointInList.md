# Point3dList.ClosestPointInList Method 
 

Finds the point in a list of points that is closest to a test point.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Point3d ClosestPointInList(
	IList<Point3d> list,
	Point3d testPoint
)
```

**VB**<br />
``` VB
Public Shared Function ClosestPointInList ( 
	list As IList(Of Point3d),
	testPoint As Point3d
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A list of points.</dd><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to compare against.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />A point.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>List must contain at least one point and testPoint must be valid.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Collections_Point3dList">Point3dList Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />