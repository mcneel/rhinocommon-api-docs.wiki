# TaperSpaceMorph Constructor 
 

Constructs a taper space morph.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public TaperSpaceMorph(
	Point3d start,
	Point3d end,
	double startRadius,
	double endRadius,
	bool bFlat,
	bool infiniteTaper
)
```

**VB**<br />
``` VB
Public Sub New ( 
	start As Point3d,
	end As Point3d,
	startRadius As Double,
	endRadius As Double,
	bFlat As Boolean,
	infiniteTaper As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>start</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Start of the taper axis.</dd><dt>end</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />End of the taper axis.</dd><dt>startRadius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Radius at start point.</dd><dt>endRadius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Radius at end point.</dd><dt>bFlat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then a one-directional, one-dimensional taper is created.</dd><dt>infiniteTaper</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, the deformation takes place only the length of the axis. If true, the deformation happens throughout the object, even if the axis is shorter.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Morphs_TaperSpaceMorph">TaperSpaceMorph Class</a><br /><a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs Namespace</a><br />