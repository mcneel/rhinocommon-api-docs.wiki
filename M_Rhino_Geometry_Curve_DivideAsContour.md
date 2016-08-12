# Curve.DivideAsContour Method 
 

Divides this curve at fixed steps along a defined contour line.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d[] DivideAsContour(
	Point3d contourStart,
	Point3d contourEnd,
	double interval
)
```

**VB**<br />
``` VB
Public Function DivideAsContour ( 
	contourStart As Point3d,
	contourEnd As Point3d,
	interval As Double
) As Point3d()
```


#### Parameters
&nbsp;<dl><dt>contourStart</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The start of the contouring line.</dd><dt>contourEnd</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The end of the contouring line.</dd><dt>interval</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A distance to measure on the contouring axis.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>[]<br />An array of points; or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />