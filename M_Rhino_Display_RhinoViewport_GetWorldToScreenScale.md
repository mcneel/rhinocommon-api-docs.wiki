# RhinoViewport.GetWorldToScreenScale Method 
 

Gets the world to screen size scaling factor at a point in frustum.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetWorldToScreenScale(
	Point3d pointInFrustum,
	out double pixelsPerUnit
)
```

**VB**<br />
``` VB
Public Function GetWorldToScreenScale ( 
	pointInFrustum As Point3d,
	<OutAttribute> ByRef pixelsPerUnit As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>pointInFrustum</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point in frustum.</dd><dt>pixelsPerUnit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />scale = number of pixels per world unit at the 3d point. 
This out parameter is assigned during this call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation is successful.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />