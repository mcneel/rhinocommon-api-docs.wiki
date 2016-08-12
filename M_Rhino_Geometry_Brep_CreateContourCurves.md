# Brep.CreateContourCurves Method (Brep, Plane)
 

Constructs the contour curves for a brep, using a slicing plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] CreateContourCurves(
	Brep brepToContour,
	Plane sectionPlane
)
```

**VB**<br />
``` VB
Public Shared Function CreateContourCurves ( 
	brepToContour As Brep,
	sectionPlane As Plane
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>brepToContour</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />A brep or polysurface.</dd><dt>sectionPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A plane.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array with intersected curves. This array can be empty.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreateContourCurves">CreateContourCurves Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />