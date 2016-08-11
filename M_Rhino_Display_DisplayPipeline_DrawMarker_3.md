# DisplayPipeline.DrawMarker Method (Point3d, Vector3d, Color, Int32, Double, Double)
 

Draws an arrow marker as a view-aligned widget.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawMarker(
	Point3d tip,
	Vector3d direction,
	Color color,
	int thickness,
	double size,
	double rotation
)
```

**VB**<br />
``` VB
Public Sub DrawMarker ( 
	tip As Point3d,
	direction As Vector3d,
	color As Color,
	thickness As Integer,
	size As Double,
	rotation As Double
)
```


#### Parameters
&nbsp;<dl><dt>tip</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Location of arrow tip point.</dd><dt>direction</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Direction of arrow.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of arrow widget.</dd><dt>thickness</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Thickness of arrow widget lines.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Size (in pixels) of the arrow shaft.</dd><dt>rotation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Rotational angle adjustment (in radians, counter-clockwise of direction.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_DrawMarker">DrawMarker Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />