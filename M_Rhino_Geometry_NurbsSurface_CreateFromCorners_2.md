# NurbsSurface.CreateFromCorners Method (Point3d, Point3d, Point3d, Point3d, Double)
 

Makes a surface from 4 corner points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsSurface CreateFromCorners(
	Point3d corner1,
	Point3d corner2,
	Point3d corner3,
	Point3d corner4,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromCorners ( 
	corner1 As Point3d,
	corner2 As Point3d,
	corner3 As Point3d,
	corner4 As Point3d,
	tolerance As Double
) As NurbsSurface
```


#### Parameters
&nbsp;<dl><dt>corner1</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The first corner.</dd><dt>corner2</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The second corner.</dd><dt>corner3</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The third corner.</dd><dt>corner4</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The fourth corner.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Minimum edge length without collapsing to a singularity.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface</a><br />The resulting surface or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface Class</a><br /><a href="Overload_Rhino_Geometry_NurbsSurface_CreateFromCorners">CreateFromCorners Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />