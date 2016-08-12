# BrepFace.DraftAnglePoint Method 
 

Returns the surface draft angle and point at a parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool DraftAnglePoint(
	Point2d testPoint,
	double testAngle,
	Vector3d pullDirection,
	bool edge,
	out Point3d draftPoint,
	out double draftAngle
)
```

**VB**<br />
``` VB
Public Function DraftAnglePoint ( 
	testPoint As Point2d,
	testAngle As Double,
	pullDirection As Vector3d,
	edge As Boolean,
	<OutAttribute> ByRef draftPoint As Point3d,
	<OutAttribute> ByRef draftAngle As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />The u,v parameter on the face to evaluate.</dd><dt>testAngle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The angle in radians to test.</dd><dt>pullDirection</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />The pull direction.</dd><dt>edge</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Restricts the point placement to an edge.</dd><dt>draftPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The draft angle point.</dd><dt>draftAngle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The draft angle in radians.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if successful, false otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />