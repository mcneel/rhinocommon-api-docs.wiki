# Brep.CreatePatch Method (IEnumerable(GeometryBase), Int32, Int32, Double)
 

Constructs a brep patch. 
This is the simple version of fit that uses a plane with u x v spans. It makes a plane by fitting to the points from the input geometry to use as the starting surface. The surface has the specified u and v span count.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep CreatePatch(
	IEnumerable<GeometryBase> geometry,
	int uSpans,
	int vSpans,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreatePatch ( 
	geometry As IEnumerable(Of GeometryBase),
	uSpans As Integer,
	vSpans As Integer,
	tolerance As Double
) As Brep
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>)<br />A combination of <a href="T_Rhino_Geometry_Curve">curves</a>, brep trims, <a href="T_Rhino_Geometry_Point">points</a>, <a href="T_Rhino_Geometry_PointCloud">point clouds</a> or <a href="T_Rhino_Geometry_Mesh">meshes</a>. Curves and trims are sampled to get points. Trims are sampled for points and normals.</dd><dt>uSpans</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of spans in the U direction.</dd><dt>vSpans</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of spans in the V direction.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance used by input analysis functions for loop finding, trimming, etc.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A brep fit through input on success, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreatePatch">CreatePatch Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />