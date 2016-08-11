# CustomDisplay.AddVector Method (Point3d, Vector3d, Color, Boolean)
 

Adds a new, colored vector to the display list.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void AddVector(
	Point3d anchor,
	Vector3d span,
	Color color,
	bool drawAnchor
)
```

**VB**<br />
``` VB
Public Sub AddVector ( 
	anchor As Point3d,
	span As Vector3d,
	color As Color,
	drawAnchor As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>anchor</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Anchor point of vector.</dd><dt>span</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Direction and magnitude of vector.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of vector.</dd><dt>drawAnchor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Include a point at the vector anchor.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_CustomDisplay">CustomDisplay Class</a><br /><a href="Overload_Rhino_Display_CustomDisplay_AddVector">AddVector Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />