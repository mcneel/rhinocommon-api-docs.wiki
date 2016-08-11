# RhinoViewport.IsVisible Method (Point3d)
 

Deterines if a world coordinate point is visible in the viewing frustum.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsVisible(
	Point3d point
)
```

**VB**<br />
``` VB
Public Function IsVisible ( 
	point As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point that is tested for visibility.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the point is visible; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="Overload_Rhino_Display_RhinoViewport_IsVisible">IsVisible Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />