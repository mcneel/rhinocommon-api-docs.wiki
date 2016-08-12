# SpaceMorph.MorphPoint Method 
 

Morphs an Euclidean point. 
This method is abstract.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public abstract Point3d MorphPoint(
	Point3d point
)
```

**VB**<br />
``` VB
Public MustOverride Function MorphPoint ( 
	point As Point3d
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point that will be morphed by this function.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />Resulting morphed point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_SpaceMorph">SpaceMorph Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />