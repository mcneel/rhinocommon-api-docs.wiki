# Plane.RemapToPlaneSpace Method 
 

Convert a point from World space coordinates into Plane space coordinates.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool RemapToPlaneSpace(
	Point3d ptSample,
	out Point3d ptPlane
)
```

**VB**<br />
``` VB
Public Function RemapToPlaneSpace ( 
	ptSample As Point3d,
	<OutAttribute> ByRef ptPlane As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>ptSample</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />World point to remap.</dd><dt>ptPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point in plane (s,t,d) coordinates.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Remarks
D stands for distance, not disease.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Plane">Plane Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />