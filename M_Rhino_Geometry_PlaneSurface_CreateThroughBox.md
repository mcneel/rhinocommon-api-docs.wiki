# PlaneSurface.CreateThroughBox Method (Line, Vector3d, BoundingBox)
 

Makes a plane that includes a line and a vector and goes through a bounding box.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static PlaneSurface CreateThroughBox(
	Line lineInPlane,
	Vector3d vectorInPlane,
	BoundingBox box
)
```

**VB**<br />
``` VB
Public Shared Function CreateThroughBox ( 
	lineInPlane As Line,
	vectorInPlane As Vector3d,
	box As BoundingBox
) As PlaneSurface
```


#### Parameters
&nbsp;<dl><dt>lineInPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />A line that will lie on the plane.</dd><dt>vectorInPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A vector the direction of which will be in plane.</dd><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />A box to cut through.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_PlaneSurface">PlaneSurface</a><br />A new plane surface on success, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PlaneSurface">PlaneSurface Class</a><br /><a href="Overload_Rhino_Geometry_PlaneSurface_CreateThroughBox">CreateThroughBox Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />