# SplopSpaceMorph Constructor (Plane, Surface, Point2d, Double)
 

Constructs a flow space morph.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public SplopSpaceMorph(
	Plane plane,
	Surface surface,
	Point2d surfaceParam,
	double scale
)
```

**VB**<br />
``` VB
Public Sub New ( 
	plane As Plane,
	surface As Surface,
	surfaceParam As Point2d,
	scale As Double
)
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Source plane of deformation.</dd><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />Surface to wrap objects onto.</dd><dt>surfaceParam</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />U,V parameter on surface used for orienting.</dd><dt>scale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Scale factor.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Morphs_SplopSpaceMorph">SplopSpaceMorph Class</a><br /><a href="Overload_Rhino_Geometry_Morphs_SplopSpaceMorph__ctor">SplopSpaceMorph Overload</a><br /><a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs Namespace</a><br />