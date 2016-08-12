# Line.ClosestPoint Method 
 

Finds the point on the (in)finite line segment that is closest to a test point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d ClosestPoint(
	Point3d testPoint,
	bool limitToFiniteSegment
)
```

**VB**<br />
``` VB
Public Function ClosestPoint ( 
	testPoint As Point3d,
	limitToFiniteSegment As Boolean
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to project onto the line.</dd><dt>limitToFiniteSegment</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the projection is limited to the finite line segment.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The point on the (in)finite line that is closest to testPoint.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Line">Line Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />