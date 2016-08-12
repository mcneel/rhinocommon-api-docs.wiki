# Brep.CreatePatch Method (IEnumerable(GeometryBase), Surface, Double)
 

Constructs a brep patch. 
This is the simple version of fit that uses a specified starting surface.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep CreatePatch(
	IEnumerable<GeometryBase> geometry,
	Surface startingSurface,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreatePatch ( 
	geometry As IEnumerable(Of GeometryBase),
	startingSurface As Surface,
	tolerance As Double
) As Brep
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>)<br />Combination of Curves, BrepTrims, Points, PointClouds or Meshes. Curves and trims are sampled to get points. Trims are sampled for points and normals.</dd><dt>startingSurface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />A starting surface (can be null).</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance used by input analysis functions for loop finding, trimming, etc.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />Brep fit through input on success, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreatePatch">CreatePatch Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />