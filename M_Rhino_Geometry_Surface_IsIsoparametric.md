# Surface.IsIsoparametric Method (BoundingBox)
 

Determines if a 2d bounding box is iso-parameteric in the parameter space of this surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public IsoStatus IsIsoparametric(
	BoundingBox bbox
)
```

**VB**<br />
``` VB
Public Function IsIsoparametric ( 
	bbox As BoundingBox
) As IsoStatus
```


#### Parameters
&nbsp;<dl><dt>bbox</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Bounding box to test.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_IsoStatus">IsoStatus</a><br />IsoStatus flag describing the iso-parametric relationship between the surface and the bounding box.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_IsIsoparametric">IsIsoparametric Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />