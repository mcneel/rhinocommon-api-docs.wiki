# RhinoViewport.WorldToClient Method 
 

Convert a point from world coordinates in the viewport to a 2d screen point in the local coordinates of the viewport (X/Y of point is relative to top left corner of viewport on screen)

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Point2d WorldToClient(
	Point3d worldPoint
)
```

**VB**<br />
``` VB
Public Function WorldToClient ( 
	worldPoint As Point3d
) As Point2d
```


#### Parameters
&nbsp;<dl><dt>worldPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The 3D point in world coordinates.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point2d">Point2d</a><br />The 2D point on the screen.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />