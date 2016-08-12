# Surface.CreateSoftEditSurface Method 
 

Creates a soft edited surface from an exising surface using a smooth field of influence.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Surface CreateSoftEditSurface(
	Surface surface,
	Point2d uv,
	Vector3d delta,
	double uLength,
	double vLength,
	double tolerance,
	bool fixEnds
)
```

**VB**<br />
``` VB
Public Shared Function CreateSoftEditSurface ( 
	surface As Surface,
	uv As Point2d,
	delta As Vector3d,
	uLength As Double,
	vLength As Double,
	tolerance As Double,
	fixEnds As Boolean
) As Surface
```


#### Parameters
&nbsp;<dl><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />The surface to soft edit.</dd><dt>uv</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />A point in the parameter space to move from. This location on the surface is moved, and the move is smoothly tapered off with increasing distance along the surface from this parameter.</dd><dt>delta</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />The direction and magitude, or maximum distance, of the move.</dd><dt>uLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance along the surface's u-direction from the editing point over which the strength of the editing falls off smoothly.</dd><dt>vLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance along the surface's v-direction from the editing point over which the strength of the editing falls off smoothly.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The active document's model absolute tolerance.</dd><dt>fixEnds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Keeps edge locations fixed.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />The soft edited surface if successful. null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />