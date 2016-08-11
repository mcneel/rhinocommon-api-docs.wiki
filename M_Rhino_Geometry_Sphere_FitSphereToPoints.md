# Sphere.FitSphereToPoints Method 
 

Attempts to fit a sphere to a collection of points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Sphere FitSphereToPoints(
	IEnumerable<Point3d> points
)
```

**VB**<br />
``` VB
Public Shared Function FitSphereToPoints ( 
	points As IEnumerable(Of Point3d)
) As Sphere
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Points to fit. The collection must contain at least two points.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Sphere">Sphere</a><br />The Sphere that best approximates the points or Sphere.Unset on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Sphere">Sphere Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />