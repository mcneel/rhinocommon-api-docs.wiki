# Brep.CreatePatch Method (IEnumerable(GeometryBase), Surface, Int32, Int32, Boolean, Boolean, Double, Double, Double, Boolean[], Double)
 

Constructs a brep patch using all controls

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep CreatePatch(
	IEnumerable<GeometryBase> geometry,
	Surface startingSurface,
	int uSpans,
	int vSpans,
	bool trim,
	bool tangency,
	double pointSpacing,
	double flexibility,
	double surfacePull,
	bool[] fixEdges,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreatePatch ( 
	geometry As IEnumerable(Of GeometryBase),
	startingSurface As Surface,
	uSpans As Integer,
	vSpans As Integer,
	trim As Boolean,
	tangency As Boolean,
	pointSpacing As Double,
	flexibility As Double,
	surfacePull As Double,
	fixEdges As Boolean(),
	tolerance As Double
) As Brep
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>)<br />A combination of <a href="T_Rhino_Geometry_Curve">curves</a>, brep trims, <a href="T_Rhino_Geometry_Point">points</a>, <a href="T_Rhino_Geometry_PointCloud">point clouds</a> or <a href="T_Rhino_Geometry_Mesh">meshes</a>. Curves and trims are sampled to get points. Trims are sampled for points and normals.</dd><dt>startingSurface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />A starting surface (can be null).</dd><dt>uSpans</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of surface spans used when a plane is fit through points to start in the U direction.</dd><dt>vSpans</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of surface spans used when a plane is fit through points to start in the U direction.</dd><dt>trim</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, try to find an outer loop from among the input curves and trim the result to that loop</dd><dt>tangency</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, try to find brep trims in the outer loop of curves and try to fit to the normal direction of the trim's surface at those locations.</dd><dt>pointSpacing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Basic distance between points sampled from input curves.</dd><dt>flexibility</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Determines the behavior of the surface in areas where its not otherwise controlled by the input. Lower numbers make the surface behave more like a stiff material; higher, less like a stiff material. That is, each span is made to more closely match the spans adjacent to it if there is no input geometry mapping to that area of the surface when the flexibility value is low. The scale is logrithmic. Numbers around 0.001 or 0.1 make the patch pretty stiff and numbers around 10 or 100 make the surface flexible.</dd><dt>surfacePull</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tends to keep the result surface where it was before the fit in areas where there is on influence from the input geometry</dd><dt>fixEdges</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a>[]<br />Array of four elements. Flags to keep the edges of a starting (untrimmed) surface in place while fitting the interior of the surface. Order of flags is left, bottom, right, top</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance used by input analysis functions for loop finding, trimming, etc.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A brep fit through input on success, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreatePatch">CreatePatch Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />