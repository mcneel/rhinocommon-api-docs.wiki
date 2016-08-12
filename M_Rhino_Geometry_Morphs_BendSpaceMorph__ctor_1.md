# BendSpaceMorph Constructor (Point3d, Point3d, Point3d, Double, Boolean, Boolean)
 

Constructs a bend space morph.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BendSpaceMorph(
	Point3d start,
	Point3d end,
	Point3d point,
	double angle,
	bool straight,
	bool symmetric
)
```

**VB**<br />
``` VB
Public Sub New ( 
	start As Point3d,
	end As Point3d,
	point As Point3d,
	angle As Double,
	straight As Boolean,
	symmetric As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>start</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Start of spine that represents the original orientation of the object.</dd><dt>end</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />End of spine.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Used for bend direction.</dd><dt>angle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Bend angle in radians.</dd><dt>straight</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, then point determines the region to bend. If true, only the spine region is bent.</dd><dt>symmetric</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, then only one end of the object bends. If true, then the object will bend symmetrically around the center if you start the spine in the middle of the object.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Morphs_BendSpaceMorph">BendSpaceMorph Class</a><br /><a href="Overload_Rhino_Geometry_Morphs_BendSpaceMorph__ctor">BendSpaceMorph Overload</a><br /><a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs Namespace</a><br />