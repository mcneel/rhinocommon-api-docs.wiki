# Brep.RebuildTrimsForV2 Method 
 

No support is available for this function. 
Expert user function used by MakeValidForV2 to convert trim curves from one surface to its NURBS form. After calling this function, you need to change the surface of the face to a NurbsSurface.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void RebuildTrimsForV2(
	BrepFace face,
	NurbsSurface nurbsSurface
)
```

**VB**<br />
``` VB
Public Sub RebuildTrimsForV2 ( 
	face As BrepFace,
	nurbsSurface As NurbsSurface
)
```


#### Parameters
&nbsp;<dl><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />Face whose underlying surface has a parameterization that is different from its NURBS form.</dd><dt>nurbsSurface</dt><dd>Type: <a href="T_Rhino_Geometry_NurbsSurface">Rhino.Geometry.NurbsSurface</a><br />NURBS form of the face's underlying surface.</dd></dl>

## Remarks
Don't call this function unless you know exactly what you are doing.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />