# RhinoViewport.GetPickTransform Method (Rectangle)
 

Takes a rectangle in screen coordinates and returns a transformation that maps the 3d frustum defined by the rectangle to a -1/+1 clipping coordinate box.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Transform GetPickTransform(
	Rectangle clientRectangle
)
```

**VB**<br />
``` VB
Public Function GetPickTransform ( 
	clientRectangle As Rectangle
) As Transform
```


#### Parameters
&nbsp;<dl><dt>clientRectangle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />The client rectangle.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="Overload_Rhino_Display_RhinoViewport_GetPickTransform">GetPickTransform Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />