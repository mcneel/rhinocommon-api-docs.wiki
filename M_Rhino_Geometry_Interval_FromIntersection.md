# Interval.FromIntersection Method 
 

Returns a new Interval that is the Intersection of the two input Intervals.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Interval FromIntersection(
	Interval a,
	Interval b
)
```

**VB**<br />
``` VB
Public Shared Function FromIntersection ( 
	a As Interval,
	b As Interval
) As Interval
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The first input interval.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The second input interval.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Interval">Interval</a><br />If the intersection is not empty, then intersection = [max(a.Min(),b.Min()), min(a.Max(),b.Max())] The interval [ON.UnsetValue,ON.UnsetValue] is considered to be the empty set interval. The result of any intersection involving an empty set interval or disjoint intervals is the empty set interval.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />