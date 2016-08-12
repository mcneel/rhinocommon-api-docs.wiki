# Line.DistanceTo Method 
 

Compute the shortest distance between this line segment and a test point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double DistanceTo(
	Point3d testPoint,
	bool limitToFiniteSegment
)
```

**VB**<br />
``` VB
Public Function DistanceTo ( 
	testPoint As Point3d,
	limitToFiniteSegment As Boolean
) As Double
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point for distance computation.</dd><dt>limitToFiniteSegment</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the distance is limited to the finite line segment.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The shortest distance between this line segment and testPoint.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Line">Line Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />