# MaelstromSpaceMorph Constructor 
 

Constructs a maelstrom space morph.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public MaelstromSpaceMorph(
	Plane plane,
	double radius0,
	double radius1,
	double angle
)
```

**VB**<br />
``` VB
Public Sub New ( 
	plane As Plane,
	radius0 As Double,
	radius1 As Double,
	angle As Double
)
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane on which the base circle will lie. Origin of the plane will be the center point of the circle.</dd><dt>radius0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />First radius.</dd><dt>radius1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Second radius.</dd><dt>angle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Coil angle in radians.</dd></dl>

## Remarks

If radius0 = radius1 > 0, then the morph is a rotation where the angle of rotation is proportional to the radius. If radius0 < radius1, then everything inside of the circle of radius radius0 if fixed, the rotation angle increases smoothly from 0 at radius0 to m_a at radius1, and everything outside of the circle of radius radius1 is rotated by angle. If radius0 > radius1, then everything outside of the circle of radius radius0 if fixed, the rotation angle increases smoothly from 0 at radius0 to m_a at radius1, and everything inside of the circle of radius radius1 is rotated by angle.


## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Morphs_MaelstromSpaceMorph">MaelstromSpaceMorph Class</a><br /><a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs Namespace</a><br />