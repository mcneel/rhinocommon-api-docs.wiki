# CurveIntersections.CopyTo Method 
 

Copies all intersection results into another array, departing at an index in the target array.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	IntersectionEvent[] array,
	int arrayIndex
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As IntersectionEvent(),
	arrayIndex As Integer
)
```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_Rhino_Geometry_Intersect_IntersectionEvent">Rhino.Geometry.Intersect.IntersectionEvent</a>[]<br />The target array. This value cannot be null.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Zero-based index in which to start the copy.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0efx51xw" target="_blank">ICollection(T).CopyTo(T[], Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If array is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If arrayIndex is less than 0.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>If array is multi-dimensional; or if arrayIndex is larger than or equal to the length of this collection; or this collection contains more IntersectionEvents than the ones that can be stored in array after and including arrayIndex.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_CurveIntersections">CurveIntersections Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />