# Sphere.ClosestParameter Method 
 

Finds the angle parameters on this sphere that are closest to a test point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ClosestParameter(
	Point3d testPoint,
	out double longitudeRadians,
	out double latitudeRadians
)
```

**VB**<br />
``` VB
Public Function ClosestParameter ( 
	testPoint As Point3d,
	<OutAttribute> ByRef longitudeRadians As Double,
	<OutAttribute> ByRef latitudeRadians As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to project onto the sphere.</dd><dt>longitudeRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The longitudinal angle (in radians; 0.0 to 2pi) where the sphere approaches testPoint best.</dd><dt>latitudeRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The latitudinal angle (in radians; -0.5pi to +0.5pi) where the sphere approaches testPoint best.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure. This function will fail if the point it coincident with the sphere center.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Sphere">Sphere Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />