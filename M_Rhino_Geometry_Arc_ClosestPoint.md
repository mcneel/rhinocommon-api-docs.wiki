# Arc.ClosestPoint Method 
 

Computes the point on an arc that is closest to a test point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d ClosestPoint(
	Point3d testPoint
)
```

**VB**<br />
``` VB
Public Function ClosestPoint ( 
	testPoint As Point3d
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to get close to.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The point on the arc that is closest to testPoint. If testPoint is the center of the arc, then the starting point of the arc is returned. UnsetPoint on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Arc">Arc Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />